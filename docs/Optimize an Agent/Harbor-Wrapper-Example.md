Below is an example of a harbor_wrapper.py file:

```python
# SPDX-FileCopyrightText: Copyright (c) 2025-2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

"""
Example of a harbor_wrapper.py adapter.
"""

from __future__ import annotations

import fnmatch
import logging
import shlex
from pathlib import Path

from harbor import AgentContext, BaseAgent, BaseEnvironment

logger = logging.getLogger(__name__)

AGENT_DIR = Path(__file__).parent

# EXCLUDE lists files that must not be included in the code when Harbor runs the agent.
# You should exclude any extraneous files, caches, 
# and any files that may contain sensitive information like credentials. 

EXCLUDE = {
    "eval-and-optimize",
    "__pycache__",
    ".git",
    ".claude",
    ".uv",
    ".venv",
    ".env",
    ".env.example",
    "traces",
    "artifacts",
    "dataset",
    "scripts",
}
EXCLUDE_GLOB = {"output.*", "*.md"}


class SymlinkedUploadError(RuntimeError):
    """A selected upload path is, or contains, a symlink."""


def _reject_symlinks(entries: list[Path]) -> None:
    """Raise if any selected entry is a symlink or holds one at any depth.

    Args:
        entries: Top-level paths selected for upload.

    Raises:
        SymlinkedUploadError: naming the first offending path.
    """
    for entry in entries:
        offenders = [entry] if entry.is_symlink() else []
        if entry.is_dir() and not entry.is_symlink():
            offenders.extend(child for child in entry.rglob("*") if child.is_symlink())
        if offenders:
            raise SymlinkedUploadError(
                f"refusing to upload {offenders[0]}: it is a symlink, and following it would copy "
                "host files outside the agent directory into the task container"
            )


class WrappedAgent(BaseAgent):
    """Upload this agent directory into the container and run one task."""

    @staticmethod
    def name() -> str:
        """Return the agent name Harbor records for a trial."""
        return "smoke-agent"

    def version(self) -> str | None:
        """Return the agent version Harbor records for a trial."""
        return "1.0.0"

    async def setup(self, environment: BaseEnvironment) -> None:
        """Upload the agent's source files. NOOA is already installed in the image."""
        selected = [
            entry
            for entry in AGENT_DIR.iterdir()
            if entry.name not in EXCLUDE and not any(fnmatch.fnmatch(entry.name, pattern) for pattern in EXCLUDE_GLOB)
        ]
        # Refuse symlinks before uploading anything. upload_dir follows them, so a
        # link anywhere in a selected subtree would copy host files into the
        # container. Scanned up front so a rejection cannot leave a half-populated
        # /app.
        _reject_symlinks(selected)
        for entry in selected:
            if entry.is_file():
                await environment.upload_file(entry, f"/app/{entry.name}")
            elif entry.is_dir():
                await environment.upload_dir(entry, f"/app/{entry.name}")
        logger.info("[setup] uploaded agent sources to /app")

    async def run(
        self,
        instruction: str,
        environment: BaseEnvironment,
        context: AgentContext,
    ) -> None:
        """Execute the agent on *instruction* inside the task container."""
        session_id = self.session_id or "local"
        proc = await environment.exec(
            f"cd /app && python main.py --prompt {shlex.quote(instruction.strip())} "
            f"--session-id {shlex.quote(session_id)}"
        )

        # Nothing is copied here: Harbor collects /app/artifacts and /app/traces
        # after this method returns, per the declarations described above.
        context.metadata = {
            "stdout": proc.stdout,
            "stderr": proc.stderr,
            "returncode": proc.return_code,
        }
        if proc.return_code != 0:
            raise RuntimeError(f"Agent process failed with exit code {proc.return_code}: {proc.stderr or proc.stdout}")
```

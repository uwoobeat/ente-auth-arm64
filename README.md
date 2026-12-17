# Ente Auth ARM64 build

Public validation build of Ente Auth v4.4.27 for Linux ARM64. Source: https://github.com/ente-io/ente/tree/auth-v4.4.27 (AGPL-3.0). The workflow pins upstream commit and Flutter revision. Flutter 3.50.3 includes ARM64 Linux desktop fontconfig support; CI verifies the engine linkage. The build updates the workspace meta dependency to 1.19.0 and the workspace test dependency to 1.32.0 for compatibility with that Flutter SDK. Artifacts are unsigned, unofficial, and expire after seven days. Manual execution only; not an auto-update feed.

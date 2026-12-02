# Blake Sims

I'm a political science major with a sociology minor at the University of Central Arkansas, graduating in spring 2027. I like figuring out how software works, solving practical problems, and building things that are useful.

My main interests are game recompilation, reverse engineering, AI, software development, computer hardware, and performance optimization. I am still learning, but I enjoy working through difficult technical problems and documenting what I find.

## Selected work

### Skate 3 Recomp

I contributed a Windows fix that removed on-disk executable rewriting and the hidden PowerShell cleanup process from Skate 3 Recomp. The runtime window and taskbar icon behavior stayed intact.

The original PR was closed after the fix was integrated through a separate upstream commit. The maintainer credited me as a co-author, and the change shipped in v2.1.0.

- [Original PR #209](https://github.com/mchughalex/skate3recomp/pull/209)
- [Integrated commit](https://github.com/mchughalex/skate3recomp/commit/6a0736504463d36c36ad2b468f98cf155b723a24)
- [v2.1.0 release](https://github.com/mchughalex/skate3recomp/releases/tag/v2.1.0)
- [Maintainer confirmation](https://github.com/mchughalex/skate3recomp/pull/209#issuecomment-7333222864)

An independent Windows test reported that the game still worked, the executable SHA-256 stayed unchanged, and Microsoft Defender reported no threats for that tested build. That was a test result for that build, not a claim that every detection was eliminated.

### [exsoftware](https://github.com/TRYINGTHINGSYO/exsoftware)

An evidence-backed static analysis tool for inspecting files, dependencies, capabilities, and unusual behavior without executing the analyzed file.

### [GithubArchiver](https://github.com/TRYINGTHINGSYO/GithubArchiver)

An append-only GitHub repository metadata and search project built around GH Archive, GitHub Search, SQLite, and a SvelteKit interface.

### [LiveQueue](https://github.com/TRYINGTHINGSYO/LiveQueue)

A realtime worker for routing livestream chat and queue commands across multiple streamers.

## Interests

Game recompilation Â· reverse engineering Â· AI Â· software development Â· computer hardware Â· performance optimization

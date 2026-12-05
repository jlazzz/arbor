# Setting up a Mac (Apple Silicon)

1. Install [Homebrew](https://brew.sh) if it is not there yet.
2. Clone the repo and install the tools:

   ```sh
   git clone git@github.com:jlazzz/arbor.git ~/arbor
   cd ~/arbor
   git switch develop
   brew bundle
   git config core.hooksPath .githooks
   ```

3. Start OrbStack (or Docker Desktop) once so Docker is running, then check: `docker run --rm hello-world`.
4. Google Cloud, when you reach the GKE tasks:

   ```sh
   gcloud init
   gcloud components install gke-gcloud-auth-plugin
   ```

5. Open `~/arbor` in the Claude desktop app's Code tab. Claude reads `CLAUDE.md` at the start of every session, so it has the project context.

## First prompt for Claude

> Read CLAUDE.md and docs/roadmap.md. Check that the Brewfile tools work, then start Stage 0: create a kind cluster config in deploy/kind and help me get a pod running with runtimeClassName gvisor. Explain each step.

## Notes for Apple Silicon

- kind nodes are arm64. gVisor publishes arm64 builds, but test the gVisor-on-kind task early: it is the go/no-go check for local development.
- Build images for both CPU types: `docker buildx build --platform linux/amd64,linux/arm64 ...`. GKE nodes are usually x86.
- For `runsc checkpoint` experiments, use a Linux VM (`orb create ubuntu arbor-lab`, or Lima), not Docker's hidden VM.

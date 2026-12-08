# Oveview
containers is a small project to provide various simple container builds in a controlled way principally for personal project use.

# Principals / Guides
1. Containers should be built with github actions
2. The default location for the container registry is the ghrc.io registry of github. 
3. Containers are released publically
4. Red Hat technology is used by default. E.g. Use podman not docker. Use sensible red hat base images by default
5. Don't skip on security

# Agent permission boundaries

The GitHub App token used by automated agents cannot push any commit that
touches `.github/workflows/**`. This is an intentional security boundary and
must not be worked around.

1. Agents must never commit or attempt to push a change to a file under
   `.github/workflows/`. A commit containing one is rejected at push time and
   all work in that commit is discarded, so never stage such a file.
2. When a required change — from the agent's own plan or from a review
   finding's remediation — needs an edit under `.github/workflows/`, do not
   make the edit. Emit the exact change instead as a fenced `diff` block with
   its file path and rationale, in the PR description or a PR comment, clearly
   marked for manual application by the maintainer.
3. Complete the rest of the run normally. The workflow change is a handoff to
   the maintainer, not a reason to abort, skip other work, or fail the run.

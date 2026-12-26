# Markellos Ecosystem CI/CD

Private, versioned reusable GitHub Actions workflows for the Markellos Ecosystem.

StudyApp workflows are named `studyapp-*`. Callers retain thin workflow event and concurrency wrappers, permissions, and exact immutable commit pins. GitHub evaluates the caller's repository, event, SHA and scoped token; checkout and artifacts stay within the private caller run. Billing remains with the caller. The only public endpoint is StudyApp-Releases, which receives the previously verified distribution artifacts via the existing narrowly scoped caller secret. Never store credentials here or use `secrets: inherit`.

Before updating an application's workflow pin, run the central static safety suite (`node --test tests/*.test.mjs`) and verify the actual caller checks. Keep release and publish gates, approval flow, and caller workflow names/paths intact. New applications should use separate named workflows rather than receiving StudyApp's publish credential.

# Security & Quality Gates

NutriMind is committed to high-quality, secure code. The following gates are enforced:

### Static Application Security Testing (SAST)
- Android Lint

###  Dynamic Application Security Testing (DAST)
- Basic runtime testing through crash simulations and log monitoring
- Observability to detect unexpected behaviors in CI environments
- Full DAST tools (e.g., OWASP ZAP, MobSF) not yet integrated

###  Software Composition Analysis (SCA)
- OWASP Dependency-Check for 3rd party vulnerabilities

###  Pull Request Rules
- Build must pass
- No critical vulnerabilities
- 80%+ test coverage
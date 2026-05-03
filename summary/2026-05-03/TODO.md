# DevSecOps Sub-Agents - TODO List (2026-05-03)

## High-Level Tasks
- [ ] **Core Infrastructure**: Implement the `watchdog` monitoring system to trigger agent evaluations on file changes.
- [ ] **Agent Scaffolding**: Create the directory structure and base classes for all sub-agents.

## Agent Specific Implementations
- [ ] **Security Professional**:
    - [ ] Integrate local SAST/DAST tools.
    - [ ] Implement OWASP Top 10 rule checks.
    - [ ] Create audit log generation for deployments.
- [ ] **Developer Agent**:
    - [ ] Setup FastAPI service for IDE communication.
    - [ ] Implement real-time linting feedback.
- [ ] **Network Agent**:
    - [ ] Implement network topology evaluation.
    - [ ] Monitor and analyze API tunneling and calls.
- [ ] **OS Engineer**:
    - [ ] Implement Dockerfile and Bash script review logic.
    - [ ] Environment setup validation.

## Documentation & UX
- [ ] **Navi-style Notifications**: Implement the interactive "nudges" (VSCode pop-ups or terminal alerts).

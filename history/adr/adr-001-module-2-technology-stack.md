# ADR-001: Module 2 Technology Stack Selection

> **Scope**: Document decision clusters, not individual technology choices. Group related decisions that work together (e.g., "Frontend Stack" not separate ADRs for framework, styling, deployment).

- **Status:** Accepted
- **Date:** 2025-12-23
- **Feature:** Module 2: The Digital Twin (Gazebo & Unity)
- **Context:** Selection of technology stack for creating educational content about digital twins using Gazebo and Unity for AI and robotics students

<!-- Significance checklist (ALL must be true to justify this ADR)
     1) Impact: Long-term consequence for architecture/platform/security?
     2) Alternatives: Multiple viable options considered with tradeoffs?
     3) Scope: Cross-cutting concern (not an isolated detail)?
     If any are false, prefer capturing as a PHR note instead of an ADR. -->

## Decision

Selected the following technology stack for Module 2 educational content:

- **Documentation Framework**: Docusaurus v3.x for static site generation with Markdown support
- **Physics Simulation**: Gazebo Harmonic or later for realistic physics modeling
- **Digital Twin Visualization**: Unity 2022.3 LTS for high-fidelity 3D representation
- **Robotics Middleware**: ROS 2 Humble Hawksbill for communication and control
- **Programming Languages**: Python 3.8+ for ROS 2 nodes, C# for Unity scripts

This stack will be used to create educational content covering physics simulation, digital twins, and sensor simulation for humanoid robotics applications.

## Consequences

### Positive

- Comprehensive coverage of industry-standard tools for robotics simulation
- Docusaurus provides excellent Markdown support and documentation features
- Gazebo offers realistic physics simulation with ROS 2 integration
- Unity provides high-fidelity visualization for digital twin applications
- LTS versions ensure long-term support and stability
- All technologies have strong community support and documentation
- Compatible workflow for creating synchronized simulation environments

### Negative

- Complex setup process requiring multiple software installations
- Steep learning curve for students new to these technologies
- Resource-intensive tools requiring capable hardware
- Potential compatibility issues between different technology versions
- Maintenance overhead of keeping multiple technology stacks current

## Alternatives Considered

Alternative Stack A: Webots + Unity + ROS 2
- Physics simulation with Webots instead of Gazebo
- Why rejected: Less industry adoption, smaller community, limited humanoid robotics support

Alternative Stack B: Custom Web-based Simulation + Three.js + ROS 2
- Browser-based simulation instead of Gazebo/Unity desktop applications
- Why rejected: Limited physics accuracy, less realistic simulation capabilities, no HRI features

Alternative Stack C: Ignition Gazebo + Unreal Engine + ROS 2
- Modern Ignition Gazebo instead of Classic Gazebo
- Unreal Engine instead of Unity for visualization
- Why rejected: Newer technologies with less stable APIs, steeper learning curve, less educational-focused documentation

## References

- Feature Spec: specs/001-digital-twin-sim/spec.md
- Implementation Plan: specs/001-digital-twin-sim/plan.md
- Related ADRs: None
- Evaluator Evidence: specs/001-digital-twin-sim/research.md
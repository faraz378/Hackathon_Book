# ADR-002: Module 3 Technology Stack Selection

> **Scope**: Document decision clusters, not individual technology choices. Group related decisions that work together (e.g., "Frontend Stack" not separate ADRs for framework, styling, deployment).

- **Status:** Accepted
- **Date:** 2025-12-24
- **Feature:** Module 3: The AI-Robot Brain (NVIDIA Isaac™)
- **Context:** Selection of technology stack for creating educational content about NVIDIA Isaac ecosystem for AI and robotics students

<!-- Significance checklist (ALL must be true to justify this ADR)
     1) Impact: Long-term consequence for architecture/platform/security?
     2) Alternatives: Multiple viable options considered with tradeoffs?
     3) Scope: Cross-cutting concern (not an isolated detail)?
     If any are false, prefer capturing as a PHR note instead of an ADR. -->

## Decision

Selected the following technology stack for Module 3 educational content:

- **Documentation Framework**: Docusaurus v3.x for static site generation with Markdown support
- **Simulation Environment**: NVIDIA Isaac Sim for synthetic data and training
- **Robotics Middleware**: Isaac ROS for accelerated perception and navigation
- **Navigation System**: Nav2 for humanoid path planning
- **Programming Languages**: Python 3.8+ for ROS 2 nodes, C++ for performance-critical components
- **Containerization**: Docker for consistent development environments

This stack will be used to create educational content covering Isaac Sim, Isaac ROS, and Nav2 for humanoid robot development.

## Consequences

### Positive

- Comprehensive coverage of NVIDIA's AI-robotics ecosystem
- Docusaurus provides excellent Markdown support and documentation features
- Isaac Sim offers photorealistic rendering and synthetic data generation
- Isaac ROS provides GPU-accelerated perception capabilities
- Nav2 offers mature navigation stack with humanoid extensions
- LTS versions ensure long-term support and stability
- All technologies have strong community support and documentation
- Compatible workflow for creating end-to-end AI-robotics solutions

### Negative

- Complex setup process requiring NVIDIA GPU hardware
- Steep learning curve for students new to Isaac ecosystem
- Resource-intensive tools requiring capable hardware
- Potential licensing requirements for Isaac tools
- Maintenance overhead of keeping multiple technology stacks current

## Alternatives Considered

Alternative Stack A: Gazebo + Standard ROS Perception + Nav2
- Physics simulation with Gazebo instead of Isaac Sim
- Standard ROS perception packages instead of Isaac ROS
- Why rejected: Less GPU acceleration, no synthetic data generation capabilities

Alternative Stack B: Webots + Isaac ROS + Custom Navigation
- Webots simulation instead of Isaac Sim
- Isaac ROS for perception acceleration
- Custom navigation system
- Why rejected: Less integration with NVIDIA ecosystem, limited humanoid support

Alternative Stack C: Custom Simulation + OpenVINO + ROS Navigation2D
- In-house simulation platform
- Intel OpenVINO toolkit for acceleration
- 2D navigation instead of 3D humanoid navigation
- Why rejected: No synthetic data generation, limited to 2D navigation

## References

- Feature Spec: specs/002-isaac-ai-brain/spec.md
- Implementation Plan: specs/002-isaac-ai-brain/plan.md
- Related ADRs: None
- Evaluator Evidence: specs/002-isaac-ai-brain/research.md
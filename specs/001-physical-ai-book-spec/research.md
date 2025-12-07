# Research: Physical AI Book

This document outlines the decisions made to resolve the "NEEDS CLARIFICATION" items from the implementation plan's Technical Context.

## Programming Language for Code Examples

**Decision**: Python 3.11+

**Rationale**: Python is the dominant language in the AI/ML and robotics communities. Its syntax is beginner-friendly, and it has an extensive ecosystem of libraries that are essential for Physical AI. This aligns with the constitution's principles of "Accessibility & Clarity" and "Hands-on Learning."

**Alternatives considered**:
*   **C++**: While powerful for high-performance robotics, its learning curve is too steep for the target beginner audience.
*   **JavaScript**: Good for web integration, but its library ecosystem for robotics and AI is less mature than Python's.

## Primary Dependencies

**Decision**:
*   **Docusaurus**: For the book's structure, presentation, and deployment as a static website.
*   **Python Dependencies**:
    *   **Core AI/ML**: `numpy`, `pandas`, `scikit-learn`, `keras` (with TensorFlow backend). These provide the foundation for machine learning concepts.
    *   **Physical Computing/Robotics**: `opencv-python` for computer vision and `pybullet` for simulation. These allow for practical, hands-on projects without requiring all users to have physical hardware.
    *   **Hardware Interaction (Optional)**: Libraries like `RPi.GPIO` or `micropython` will be introduced in specific lessons for hardware projects (e.g., Raspberry Pi, ESP32).

**Rationale**: This stack provides a comprehensive but accessible toolset for beginners. Docusaurus meets the project's documentation-first requirement. The Python libraries are industry-standard and provide a clear path from fundamental concepts to practical application.

**Alternatives considered**:
*   **Jupyter Books**: Another excellent tool for creating online books with code. Docusaurus was chosen as it was explicitly mentioned in the feature spec and offers more customization for a full-featured website.
*   **PyTorch**: A popular alternative to TensorFlow/Keras. Keras is generally considered to have a gentler learning curve for beginners.

## Testing Framework

**Decision**: `pytest`

**Rationale**: `pytest` has a simple, expressive syntax that is easy for beginners to learn. Its powerful features, such as fixtures and plugins, can be introduced gradually. It's the modern standard in the Python community.

**Alternatives considered**:
*   **unittest**: Python's built-in testing framework. It's more verbose and less intuitive than `pytest`, which could be a barrier for beginners.
*   **Behave**: A BDD framework. While useful, it adds a layer of abstraction (Gherkin syntax) that is not necessary for the initial learning goals of this book.
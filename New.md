**2025-05-19**
## Kubernetes ready
This [commit series](https://github.com/thiwi/valiax/commit/2fe7429522d35d0e32bc40b75bfe32f6c28dbda7) introduces the foundational Kubernetes setup for running automated tests in isolated Jobs. It replaces the previous Docker-Compose-based test infrastructure with Kubernetes-native workflows using test-backend and test-frontend Jobs. Shared volumes and ConfigMaps are used for initialization scripts and test result storage.

This migration lays the groundwork for a scalable, containerized architecture where multiple worker instances can be orchestrated in parallel — an essential capability for running large numbers of complex validation rules efficiently in the future.

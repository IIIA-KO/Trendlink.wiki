# Project Architecture

Trendlink follows the Clean Architecture pattern, ensuring separation of concerns across the application layers.

## Layers:
1. **Domain Layer**: Contains core business logic.
2. **Application Layer**: Responsible for handling commands and queries.
3. **Infrastructure Layer**: Interacts with external systems like databases and authentication services.
4. **API Layer**: Exposes REST endpoints to communicate with the frontend.
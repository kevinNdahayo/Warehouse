# Architecture Diagrams (C4)

C4 diagrams for the Warehouse System. Each diagram has a `.drawio` source (open it at [app.diagrams.net](https://app.diagrams.net) or in the draw.io plugin to edit) and a `.png` export.

The technology stack follows the Recipe System C4 example:

| Part | Technology |
|---|---|
| Warehouse UI | Single-page app: JavaScript, Vue, Vuetify |
| Warehouse API | Node, Express, JavaScript |
| Warehouse Database | MySQL |
| Hosting | AWS EC2 server (Node and MySQL) |

## 1. Context

Who uses the Warehouse System and what it talks to.

![C4 Context Diagram](01-context.png)

## 2. Container

The UI, API and database inside the Warehouse System.

![C4 Container Diagram](02-container.png)

## 3. Component

The parts inside the Warehouse API, with the features each one serves.

![C4 Component Diagram](03-component.png)

## 4. Deployment

Where each container runs.

![C4 Deployment Diagram](04-deployment.png)

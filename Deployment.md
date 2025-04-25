# Deployment Strategy

### Multi-Environment Support

- **Staging**: CI workflows auto-deploy to Firebase Test project
- **Production**: Uses Blue-Green strategy with Firebase Hosting/App Distribution

### APK Distribution

- Built on CI success
- Shared via Firebase App Distribution

### Blue-Green Strategy

- `Blue`: active version
- `Green`: preview of the next release
- Easy rollback and testing without user disruption
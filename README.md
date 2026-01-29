# gRPC Users Schema

This repository acts as the **Single Source of Truth** for the Users feature contract.

It contains the Protocol Buffer definitions that are shared between the Backend and the Mobile Application.

## 📚 Tech Stack

- **[Protocol Buffers](https://protobuf.dev/) (v3)**: The language-neutral, platform-neutral extensible mechanism for serializing structured data.

## 🏗 Purpose & Architecture

This repository is designed to be consumed as a library by other services:

1.  **Backend (`grpc_users_backend`)**: Imports this to know _what to serve_.
2.  **Mobile App (`grpc_users_demo`)**: Imports this to know _what to receive_.

### Why a separate schema repo?

- **Contract-First**: The `.proto` files here are the law.
- **Independence**: Changing a field here propagates to both client and server, ensuring they never drift out of sync.
- **Versioning**: We can tag versions (e.g., `v1.0.0`) of this repository, allowing different consumers to upgrade at their own pace.

## 🚀 How to use

1.  Modify `protos/user.proto`.
2.  Run the generation scripts (or let CI/CD do it).
3.  Update the version in `pubspec.yaml` (for Dart/Flutter consumers).

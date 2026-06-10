# swift-llama-binaries

This repository hosts prebuilt `Cllama.artifactbundle.zip` release assets consumed by the `Cllama` binary target of the swift-llama Swift package. There is no source code here.

Each release tag (`llama-cpp-<tag>`) corresponds to an upstream [llama.cpp](https://github.com/ggml-org/llama.cpp) release tag and contains an SE-0482 static-library artifactbundle built from that tag for Apple platforms. Releases are published automatically by swift-llama's auto-update workflow.

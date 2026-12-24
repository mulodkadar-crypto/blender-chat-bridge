Blender Chat Bridge

A free bridge project connecting ChatGPT with Blender running on Google Colab.

Goal

Allow ChatGPT to prepare 3D modeling tasks and send them to a Blender worker running in Google Colab.

Architecture

- ChatGPT: Creates structured modeling tasks.
- GitHub: Stores task requests and results.
- Google Colab: Runs the Blender worker.
- Blender: Creates and modifies 3D scenes.

Planned workflow

1. ChatGPT creates a structured task.
2. The task is saved in the GitHub repository.
3. Google Colab checks for new tasks.
4. The worker validates the task.
5. Blender executes approved operations.
6. Output files are saved and made available to the user.

Supported output formats

- BLEND
- GLB
- FBX
- OBJ

Security

- Never store passwords or API keys in this repository.
- Never execute arbitrary Python code downloaded from GitHub.
- Validate every task before Blender executes it.
- Use an allowlist of supported operations.

Runtime

The project uses Google Colab. Free sessions may disconnect and require restarting.

Project status

Initial setup. Worker implementation and automated task exchange are next.

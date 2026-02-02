# CLAUDE.md - AI Assistant Guide for UI-TARS Repository

This document provides comprehensive guidance for AI assistants working with the UI-TARS repository.

## Repository Overview

**UI-TARS** (UI Task Automation and Reasoning System) is a next-generation native GUI agent model developed by Bytedance. This repository serves as the **documentation and information hub** for the model - it does not contain source code or training pipelines.

### What This Repository Contains
- `README.md` - Main documentation with deployment guides, benchmarks, and usage examples
- `LICENSE` - Apache License 2.0
- `UI_TARS_paper.pdf` - Full research paper
- `UI_TARS_paper_preview.pdf` - Preview version of the paper
- `figures/` - Images and diagrams for documentation

### What This Repository Does NOT Contain
- Model source code or training code
- Python packages or JavaScript modules
- Build configurations (package.json, pyproject.toml, etc.)
- Test suites or CI/CD pipelines

## Project Architecture

UI-TARS integrates four core components into a single Vision-Language Model (VLM):

1. **Perception** - Multimodal input processing for GUI understanding
2. **Reasoning** - System 1 (fast intuitive) & System 2 (deliberate planning) reasoning
3. **Action** - Unified action space for desktop, mobile, and web platforms
4. **Memory** - Short-term (task-specific) and long-term (historical) memory

### Model Architecture
- Built on **Qwen2-VL** as the foundation
- Available in three sizes: **2B**, **7B**, and **72B** parameters
- Two training variants: **SFT** (Supervised Fine-Tuning) and **DPO** (Direct Preference Optimization)
- DPO variants (7B-DPO, 72B-DPO) are recommended for best performance

## Key Technical Concepts

### Action Space Format
UI-TARS uses a standardized action format with coordinate-based positioning:

```
click(start_box='<|box_start|>(x,y)<|box_end|>')
```

### Coordinate System
- Coordinates are **relative** values in range [0, 1000]
- To convert to absolute coordinates:
  - `X_absolute = (X_relative × screen_width) / 1000`
  - `Y_absolute = (Y_relative × screen_height) / 1000`

### Platform-Specific Actions

**Mobile:**
- `click`, `long_press`, `type`, `scroll`, `press_home`, `press_back`, `finished`

**Desktop/Computer:**
- `click`, `left_double`, `right_single`, `drag`, `hotkey`, `type`, `scroll`, `wait`, `finished`, `call_user`

### Output Format
The model outputs structured responses:
```
Thought: [reasoning in natural language]
Action: [action function call]
```

## Deployment Options

### Cloud Deployment (Recommended for Quick Start)
- HuggingFace Inference Endpoints
- ModelScope platform (Chinese users)

### Local Deployment
1. **vLLM** (Recommended) - Requires GPU, vllm>=0.6.1
   - Tensor parallel: `-tp=1` for 7B, `-tp=4` for 72B
2. **Transformers** - Standard HuggingFace approach
3. **Ollama** - Coming soon (GGUF performance is degraded)

## Related Projects

- **[UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop)** - Desktop GUI automation application
- **[Midscene.js](https://github.com/web-infra-dev/Midscene)** - Web automation SDK with UI-TARS integration

## Model Resources

### HuggingFace Models
- [bytedance-research/UI-TARS-2B-SFT](https://huggingface.co/bytedance-research/UI-TARS-2B-SFT)
- [bytedance-research/UI-TARS-7B-SFT](https://huggingface.co/bytedance-research/UI-TARS-7B-SFT)
- [bytedance-research/UI-TARS-7B-DPO](https://huggingface.co/bytedance-research/UI-TARS-7B-DPO)
- [bytedance-research/UI-TARS-72B-SFT](https://huggingface.co/bytedance-research/UI-TARS-72B-SFT)
- [bytedance-research/UI-TARS-72B-DPO](https://huggingface.co/bytedance-research/UI-TARS-72B-DPO)

### ModelScope (Chinese Mirror)
- [bytedance-research/UI-TARS-7B-DPO](https://www.modelscope.cn/models/bytedance-research/UI-TARS-7B-DPO)

## Working with This Repository

### Common Tasks

**Updating Documentation:**
- Edit `README.md` for main documentation changes
- Add images to `figures/` directory
- Keep benchmark tables current as new evaluations are published

**Adding Deployment Guides:**
- Cloud deployment instructions in the Cloud Deployment section
- Local deployment with new frameworks in respective sections

### Documentation Conventions

1. **Markdown Formatting**
   - Use GitHub-flavored markdown
   - Tables for benchmark comparisons
   - Code blocks with language specifiers (python, bash)

2. **Links**
   - Use absolute URLs for external resources
   - HuggingFace links for model references
   - GitHub links for related projects

3. **Code Examples**
   - Include complete, runnable examples
   - Show both mobile and desktop prompt templates
   - Document API parameters (frequency_penalty=1, max_tokens=128)

4. **Benchmark Tables**
   - Bold best results
   - Include comparison with other models (GPT-4o, Claude, Gemini, etc.)
   - Separate tables by capability type (Perception, Grounding, Agent)

### File Naming Conventions
- Lowercase with hyphens for new documentation files
- Descriptive names in `figures/` directory
- Keep PDF papers at root level

## Important Notes for AI Assistants

### When Helping Users

1. **Model Selection Guidance**
   - Recommend 7B-DPO for most use cases (balanced performance)
   - Recommend 72B-DPO for maximum accuracy
   - 2B-SFT for resource-constrained environments

2. **Deployment Recommendations**
   - Cloud deployment for quick testing
   - vLLM for production local deployment
   - Avoid GGUF format (performance is degraded)

3. **Common User Questions**
   - Coordinate conversion: Always explain the 1000-scale normalization
   - Prompt templates: Provide the correct template for mobile vs desktop
   - Action space: Clarify platform-specific actions

### What NOT to Do

1. Do not suggest modifying model weights or architecture (no code in this repo)
2. Do not create fake benchmark numbers
3. Do not recommend Ollama/GGUF deployment (not yet stable)
4. Do not add unnecessary files - this is a lean documentation repository

## Citation

When referencing UI-TARS in documentation or discussions:

```bibtex
@article{qin2025ui,
  title={UI-TARS: Pioneering Automated GUI Interaction with Native Agents},
  author={Qin, Yujia and Ye, Yining and Fang, Junjie and Wang, Haoming and Liang, Shihao and Tian, Shizuo and Zhang, Junda and Li, Jiahao and Li, Yunxin and Huang, Shijue and others},
  journal={arXiv preprint arXiv:2501.12326},
  year={2025}
}
```

## License

This repository is licensed under the **Apache License 2.0**, which permits:
- Commercial use
- Modification
- Distribution
- Private use

With conditions:
- License and copyright notice must be included
- State changes made to the code
- No trademark use

## Community Resources

- **Paper**: [arXiv:2501.12326](https://arxiv.org/abs/2501.12326)
- **Discord**: [UI-TARS Community](https://discord.gg/txAE43ps)
- **HuggingFace Space**: [Demo](https://huggingface.co/spaces/bytedance-research/UI-TARS)

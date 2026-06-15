# Ansible Maya - ARCHIVED

> **⚠️ This project has been archived as of June 16, 2026**

## Why Archived?

Red Hat's official **Automation Code Assistant** (formerly Ansible Lightspeed) now provides all the capabilities this project aimed to deliver:

### Red Hat's Official Solution Includes:

✅ **BYOM (Bring Your Own Model)** - Available since December 2025  
✅ **Self-Hosted Option** - ansible-ai-connect-service ([github.com/ansible/ansible-ai-connect-service](https://github.com/ansible/ansible-ai-connect-service))  
✅ **Built-in Validation** - ansible-lint post-processing (commercial users)  
✅ **Event-Driven Integration** - Works with AAP workflows and EDA  
✅ **Multiple LLM Backends** - Google Gemini, IBM watsonx, custom OpenAI-compatible models, local Ollama  
✅ **Enterprise Support** - Backed by Red Hat  

---

## Recommended Alternatives

### For Enterprise Users with AAP:

**Use Red Hat Automation Code Assistant + RHEL AI**

- **Product Page**: Red Hat Ansible Automation Platform ([redhat.com/ansible](https://www.redhat.com/en/technologies/management/ansible))
- **Self-Hosted Backend**: ansible-ai-connect-service ([github.com/ansible/ansible-ai-connect-service](https://github.com/ansible/ansible-ai-connect-service))
- **AIOps Guide**: Event-Driven AIOps with Ansible ([ansible-tmm.github.io/solution-guides/README-AIOps.html](https://ansible-tmm.github.io/solution-guides/README-AIOps.html))
- **RHEL AI**: For on-premises LLM deployment with InstructLab

**Setup:**
```bash
# 1. Deploy ansible-ai-connect-service (self-hosted)
git clone https://github.com/ansible/ansible-ai-connect-service

# 2. Configure with local LLM (Ollama example)
export ANSIBLE_AI_MODEL_MESH_CONFIG='{"ollama": {"url": "http://localhost:11434"}}'
export ENABLE_ANSIBLE_LINT_POSTPROCESS=True

# 3. Install VS Code extension
# Search "Ansible" in VS Code extensions
```

### For Open Source / Learning:

If you need a lightweight, educational example of LLM + Ansible integration:

- **Original Implementation**: See branch `archive/original-implementation`
- **Code Reference**: All code remains available for learning purposes under Apache 2.0 license

---

## What Was Ansible Maya?

Ansible Maya was an AI-powered Ansible playbook generator with:
- Multi-LLM provider support (Claude, OpenAI, Ollama)
- Built-in ansible-lint validation
- Confidence-based recommendations
- Event-driven playbook generation

**However**, Red Hat's official solution now provides these features with:
- Better enterprise integration
- Official support
- Native AAP workflows
- Production-ready stability

---

## Archive Contents

The complete project code is preserved in:
- **Branch**: `archive/original-implementation`
- **License**: Apache 2.0 (unchanged)
- **Use Case**: Educational reference, code examples

---

## For Contributors

Thank you to everyone who showed interest in this project! The concepts explored here align with Red Hat's direction, validating the approach.

If you're interested in contributing to Ansible AI capabilities, consider:
- ansible-ai-connect-service ([github.com/ansible/ansible-ai-connect-service](https://github.com/ansible/ansible-ai-connect-service)) - Main backend service
- vscode-ansible ([github.com/ansible/vscode-ansible](https://github.com/ansible/vscode-ansible)) - VS Code extension
- ansible-lint ([github.com/ansible/ansible-lint](https://github.com/ansible/ansible-lint)) - Validation engine

---

## Questions?

- **Red Hat Automation Code Assistant**: Product Documentation ([docs.redhat.com/ansible](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform))
- **Self-Hosting Guide**: ansible-ai-connect-service README ([github.com/ansible/ansible-ai-connect-service](https://github.com/ansible/ansible-ai-connect-service/blob/main/README.md))
- **AIOps Integration**: Solution Guide ([ansible-tmm.github.io/solution-guides/README-AIOps.html](https://ansible-tmm.github.io/solution-guides/README-AIOps.html))

---

**Archived**: June 16, 2026  
**Original Author**: [@iamgini](https://github.com/iamgini)  
**License**: Apache 2.0

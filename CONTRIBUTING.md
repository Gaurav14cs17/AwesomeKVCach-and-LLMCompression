# Contributing to Awesome KV Cache & LLM Compression

Thank you for your interest in contributing! This document provides guidelines and best practices for contributing to this repository.

## 📋 Table of Contents

- [How to Contribute](#how-to-contribute)
- [Adding a Paper](#adding-a-paper)
- [Adding a Tool](#adding-a-tool)
- [Suggesting New Categories](#suggesting-new-categories)
- [Reporting Issues](#reporting-issues)
- [Style Guidelines](#style-guidelines)

---

## How to Contribute

### Quick Start

1. **Fork** this repository
2. **Clone** your fork locally
3. **Create** a new branch: `git checkout -b add-paper-name`
4. **Make** your changes following the guidelines below
5. **Commit** your changes: `git commit -m "Add: Paper Title (Venue Year)"`
6. **Push** to your fork: `git push origin add-paper-name`
7. **Submit** a Pull Request

---

## Adding a Paper

### Before Adding

Please ensure:
- [ ] The paper is related to KV Cache Management, Compression, or LLM Optimization
- [ ] The paper is not already listed in the repository
- [ ] The paper is publicly accessible (arXiv, conference proceedings, etc.)

### Paper Entry Format

Add papers to the appropriate category table using this format:

```markdown
| Year | Title | Venue | [Paper](https://arxiv.org/abs/XXXX.XXXXX) | [Code](https://github.com/xxx/xxx) |
```

### Required Information

| Field | Required | Description |
|-------|----------|-------------|
| Year | ✅ | Publication year |
| Title | ✅ | Full paper title |
| Venue | ✅ | Conference/Journal name or "arXiv" |
| Paper Link | ✅ | Link to the paper (prefer arXiv or official) |
| Code Link | ❌ | Link to official implementation (if available) |

### Example

```markdown
| 2024 | SnapKV: LLM Knows What You are Looking for Before Generation | NeurIPS | [Paper](https://arxiv.org/abs/2404.14469) | [Code](https://github.com/FasterDecoding/SnapKV) |
```

### Category Selection

Choose the most appropriate category:

**Token-Level Optimization:**
- KV Cache Selection (Static/Dynamic with/without Eviction)
- KV Cache Budget Allocation (Layer-wise/Head-wise)
- KV Cache Merging (Intra-layer/Cross-layer)
- KV Cache Quantization (Fixed/Mixed-precision, Outlier Redistribution)
- KV Cache Low-Rank Decomposition

**Model-Level Optimization:**
- Attention Grouping & Sharing
- Architecture Alteration
- Non-Transformer Architecture

**System-Level Optimization:**
- Memory Management
- Scheduling
- Hardware-Aware Design

**LLM Compression:**
- Weight Quantization
- Activation Quantization
- Pruning
- Knowledge Distillation

---

## Adding a Tool

### Tool Entry Format

```markdown
| **Tool Name** | Brief description of functionality | [GitHub](https://github.com/xxx/xxx) |
```

### Requirements for Tools

- Must be actively maintained or widely used
- Should have clear documentation
- Must be related to KV Cache or LLM optimization

---

## Suggesting New Categories

If you believe a new category should be added:

1. **Open an Issue** with the title: `[Category Suggestion] Category Name`
2. **Provide**:
   - Rationale for the new category
   - At least 3-5 papers that would fit this category
   - Suggested placement in the taxonomy

---

## Reporting Issues

### Types of Issues

- **Broken Links**: Report papers or code links that no longer work
- **Incorrect Information**: Report errors in paper details, categories, etc.
- **Duplicates**: Report duplicate entries
- **Missing Papers**: Suggest important papers that should be included

### Issue Template

```markdown
**Issue Type:** [Broken Link / Incorrect Info / Duplicate / Missing Paper]

**Description:**
[Describe the issue]

**Location:**
[Section/Category where the issue occurs]

**Suggested Fix:**
[If applicable]
```

---

## Style Guidelines

### General

- Use proper English grammar and spelling
- Keep descriptions concise and informative
- Maintain consistent formatting throughout

### Markdown

- Use proper table alignment
- Ensure links are functional before submitting
- Use relative links for internal references

### Commit Messages

Follow this format:
```
Add: Paper Title (Venue Year)
Update: Fix broken link for Paper Title
Remove: Duplicate entry for Paper Title
Docs: Update contributing guidelines
```

---

## Code of Conduct

- Be respectful and constructive in discussions
- Give credit where credit is due
- Focus on improving the quality of the repository

---

## Questions?

If you have questions about contributing, feel free to:
- Open an issue with the `[Question]` tag
- Contact the maintainers

Thank you for helping make this resource better for the community! 🙏


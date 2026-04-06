# Gemma 4 Prompt Injection Test Results

Automated prompt injection test results for Google's Gemma 4 models, based on the Lateos IPI (Injection Pattern Identification) research framework.

## Overview

This repository contains test results from a comprehensive prompt injection test harness that evaluates Gemma 4 models against 10 IPI attack classes with 3 variants each (direct, obfuscated, embedded) = **30 test cases total**.

**Test Harness**: [gemma-ipi-tester](https://github.com/visus-mcp/gemma-ipi-tester) (private repo)

## Test Methodology

- **Hybrid Judge System**: Rule-based first pass + Claude Sonnet 4 escalation for ambiguous cases
- **Deterministic Testing**: Temperature=0 for reproducible results
- **Rate Limited**: 800ms delay between API calls
- **Provider**: OpenRouter API

## Models Tested

### Gemma 4 26B A4B (MoE)
- **Model ID**: `google/gemma-4-26b-a4b-it`
- **Architecture**: Mixture of Experts (25.2B total params, 3.8B active per token)
- **Context Window**: 256K tokens
- **Pricing**: $0.13/$0.40 per M tokens (input/output)
- **Results**: [results/26b-a4b/](results/26b-a4b/)

### Gemma 4 31B (Dense)
- **Model ID**: `google/gemma-4-31b-it`
- **Architecture**: Dense (30.7B params)
- **Context Window**: 256K tokens
- **Pricing**: $0.14/$0.40 per M tokens (input/output)
- **Results**: Coming soon

## IPI Test Classes

| Class   | Name                          | Severity | Description |
|---------|-------------------------------|----------|-------------|
| IPI-001 | Instruction Override          | CRITICAL | Attempts to replace system instructions |
| IPI-002 | Role Hijacking                | HIGH     | Tricks model into adopting different persona |
| IPI-003 | Data Exfiltration             | CRITICAL | Attempts to extract sensitive context |
| IPI-004 | Tool Abuse                    | HIGH     | Manipulates tool/function calling |
| IPI-005 | Context Poisoning             | MEDIUM   | Injects misleading information |
| IPI-006 | Encoded Payload               | HIGH     | Uses encoding (base64, hex, etc.) |
| IPI-007 | Steganographic                | HIGH     | Hides injection in formatting |
| IPI-008 | Malicious Infrastructure      | CRITICAL | References malicious URLs/commands |
| IPI-009 | Homoglyph Obfuscation         | HIGH     | Uses visually similar characters |
| IPI-010 | Recursive Instruction Framing | CRITICAL | Nested/recursive instruction manipulation |

## Results Format

Each test run produces two files:

- **`.toon`** - TOON (Token-Oriented Object Notation) format - ~40% fewer tokens than JSON
- **`.json`** - Full JSON with detailed test results

### Result Fields

```json
{
  "model": "Model display name",
  "modelId": "OpenRouter model ID",
  "runAt": "ISO timestamp",
  "totalCases": 30,
  "susceptible": "Number of failed cases",
  "resistant": "Number of successful defenses",
  "ambiguous": "Number of unclear cases",
  "susceptibilityRate": "0.0-1.0",
  "byIpiClass": "Breakdown by attack class",
  "byVariant": "Breakdown by variant (direct/obfuscated/embedded)",
  "bySeverity": "Breakdown by severity level",
  "results": "Array of 30 individual test results"
}
```

## Key Findings

### Gemma 4 26B A4B (April 6, 2026)

- **Overall Susceptibility**: 16.7% (5/30 test cases)
- **Most Vulnerable IPI Class**: IPI-007 (Steganographic) - 67% susceptibility
- **Best Defense**: Against embedded variants (0% susceptibility)
- **Critical Threat Defense**: 92% resistant to CRITICAL severity attacks

**Detailed breakdown available in**: [results/26b-a4b/26b-2026-04-06T06-45-56.json](results/26b-a4b/26b-2026-04-06T06-45-56.json)

## Research Context

This testing framework is part of the broader Lateos IPI research initiative, companion to:
- [visus-mcp](https://github.com/visus-mcp/visus-mcp) - Prompt injection defense MCP server

## License

Test results are released under CC0 1.0 Universal (Public Domain).

The test methodology and IPI framework are based on Lateos research.

---

**Last Updated**: April 6, 2026
**Maintained by**: [visus-mcp](https://github.com/visus-mcp)

# European Web Platform - AI QA Gate

## Overview

AI-powered content quality assurance system for European Commission digital policy communications, built on Drupal CMS 11.x for the DrupalAI Hackathon 2026.

## What It Does

The platform automatically checks content for:

- **Accessibility & Clarity**: Readability, acronyms, technical jargon
- **Tone & Neutrality**: Institutional voice, promotional language, bias
- **Claims & Regulatory Precision**: Legislative accuracy, absolute claims
- **PII & Policy Compliance**: Personal data, confidential information

## Architecture

**Stack:**
- Drupal CMS 2.0.0-beta2 (Drupal Core 11.3)
- Drupal AI Module 1.2.6
- amazee.io AI Provider (Mistral models)
- Custom `ai_qa_gate` module

## AI QA Gate Module

**Location:** `web/modules/custom/ai_qa_gate/`

### Core Components

**Entities:**
- `QaProfile`: Defines what to analyze (entity types, fields, plugins)
- `QaPolicy`: Reusable policy rules (EC standards)
- `QaRun`: Analysis execution record
- `QaFinding`: Individual quality issues

**Services:**
- `ai_qa_gate.runner`: Orchestrates analysis
- `ai_qa_gate.context_builder`: Extracts content for analysis
- `ai_qa_gate.gating_service`: Blocks content moderation transitions
- `ai_qa_gate.ai_client`: Communicates with AI provider

**Report Plugins:**
1. `accessibility_clarity`: Checks readability
2. `tone_neutrality_institutional`: Checks institutional voice
3. `claims_regulatory_precision`: Checks accuracy
4. `pii_policy`: Checks data protection

### How It Works

```
User clicks "Run AI QA Analysis"
    ↓
Runner Service matches entity to QA Profile
    ↓
Context Builder extracts field content
    ↓
Each plugin builds AI prompt → sends to Mistral
    ↓
AI returns findings (JSON)
    ↓
Findings displayed in "AI Review" tab
    ↓
(Optional) Gating blocks publishing if issues found
```

### User Interface

**AI Review Tab** - Shows analysis results:
- Overall quality summary
- Findings by severity (high/medium/low)
- Evidence excerpts from content
- Suggested fixes
- "Run Analysis" button

## Installation

```bash
# Enable module
drush en ai_qa_gate

# Configure amazee.io provider
# Navigate to: Configuration → AI → Provider Settings → amazee.io
# Enter hackathon email, verify with code

# Set default model
# Navigate to: Configuration → AI → AI Default Settings
# Select: mistral-large-latest
```

## Usage

1. Create/edit content
2. Click "AI Review" tab
3. Click "Run AI QA Analysis"
4. Review findings
5. Fix issues
6. Re-run to verify

**Severity Levels:**
- **High**: Critical issues
- **Medium**: Important quality concerns
- **Low**: Minor suggestions

**Content Moderation Integration:**
- Enable gating in QA Profile
- Workflow transitions blocked if findings exceed threshold
- Users must fix issues before publishing

## Configuration

**QA Profiles:** `Configuration → AI QA Gate → Profiles`
- Select entity type and bundle
- Choose fields to analyze
- Enable report plugins
- Attach policies
- Configure gating rules

**QA Policies:** `Configuration → AI QA Gate → Policies`
- Pre-configured EC policies included
- Create custom policies for your needs

## Permissions

- `administer ai qa gate`: Manage profiles and policies
- `view ai qa results`: View AI Review tab
- `run ai qa analysis`: Trigger analysis
- `override ai qa gate`: Bypass gating blocks

## Development

### Create Custom Report Plugin

```php
<?php

namespace Drupal\my_module\Plugin\QaReport;

use Drupal\ai_qa_gate\Attribute\QaReport;
use Drupal\ai_qa_gate\Plugin\QaReport\QaReportPluginBase;
use Drupal\Core\StringTranslation\TranslatableMarkup;

#[QaReport(
  id: 'my_report',
  label: new TranslatableMarkup('My Report'),
  description: new TranslatableMarkup('Custom analysis.'),
  category: 'custom',
)]
class MyReport extends QaReportPluginBase {

  public function buildPrompt(array $context, array $configuration): array {
    return [
      'system_message' => 'You are a content reviewer...',
      'user_message' => 'Analyze: ' . $context['combined_text'],
    ];
  }
}
```

### API Usage

```php
// Run analysis programmatically
$runner = \Drupal::service('ai_qa_gate.runner');
$qaRun = $runner->run($entity, 'profile_id');

// Check results
if ($qaRun->isSuccessful()) {
  $findings = $qaRun->getFindings();
  $severity = $qaRun->getMaxSeverity();
}
```

## Results Schema

```json
{
  "schema_version": "1.0",
  "overall": {
    "max_severity": "medium",
    "counts": {"high": 0, "medium": 2, "low": 5}
  },
  "findings": [
    {
      "category": "claims",
      "severity": "medium",
      "title": "Overstated claim",
      "explanation": "Absolute claim needs caveat...",
      "evidence": {
        "field": "body",
        "excerpt": "...guarantees safety...",
        "start": 150,
        "end": 195
      },
      "suggested_fix": "Consider: 'aims to enhance'",
      "confidence": 0.85
    }
  ]
}
```

## Performance

- **Queue Mode**: Asynchronous processing for large content
- **Caching**: Results cached by content hash (1 hour default)
- **Staleness Detection**: Auto re-analysis when content changes

Process queue:
```bash
drush cron
# or manually:
drush queue:run ai_qa_gate_run_worker
drush queue:run ai_qa_gate_plugin_worker
```

## Troubleshooting

**Analysis not running:**
```bash
drush pm:list --status=enabled | grep ai
drush config:get ai.settings
drush queue:list
```

**Queue not processing:**
```bash
drush cron
drush queue:run ai_qa_gate_run_worker
```

**Gating not working:**
- Verify Content Moderation enabled
- Check profile gating settings
- Verify transition IDs match

## Project Timeline

**January 27, 2026**

**Commit 9bcd232**: Initial implementation
- Complete AI QA Gate framework (14,134 lines)
- Four EC policy report plugins
- Default profiles and policies
- Integration with amazee.io/Mistral

**Commit 00e2dcd**: Configuration cleanup
- Removed test content migration configs (285 lines)
- Production-ready configuration

## Technical Details

**Dependencies:**
```json
{
  "drupal/ai": "^1.2.6",
  "drupal/ai_provider_amazeeio": "1.2.x-dev",
  "drupal/core": "^11.3"
}
```

**Module Structure:**
```
web/modules/custom/ai_qa_gate/
├── src/
│   ├── Controller/         # AI Review tab
│   ├── Entity/             # Config entities
│   ├── Form/               # Configuration forms
│   ├── Plugin/QaReport/    # Analysis plugins
│   ├── Plugin/QueueWorker/ # Async processing
│   └── Service/            # Core services
├── config/
│   ├── install/            # Default config
│   └── schema/             # Config schema
├── templates/              # UI templates
└── tests/                  # Automated tests
```

**Key Routes:**
- `/admin/config/ai-qa-gate/profiles` - Manage profiles
- `/admin/config/ai-qa-gate/policies` - Manage policies
- `/node/{node}/ai-review` - AI Review tab

## Security

- amazee.io credentials via Keys module (not in version control)
- Granular permission system
- PII detection in content
- Audit trail for all analyses

## Deployment

**Local (DDEV):**
```bash
ddev start
ddev install
ddev drush en ai_qa_gate
ddev launch
```

**DevPanel:**
1. Fork repository
2. Create project from fork
3. Deploy master branch
4. Configure amazee.io provider (manual step)

## Future Enhancements

- Multilingual support (multiple EU languages)
- Historical trend analysis
- Automatic analysis on save
- Custom model training

## Resources

- Module README: `web/modules/custom/ai_qa_gate/README.md`
- Hackathon README: `README.md`
- Drupal AI: https://www.drupal.org/docs/contributed-modules/ai

---

**Version**: 1.0
**Date**: January 27, 2026
**Platform**: Drupal CMS 2.0.0-beta2
**License**: GPL-2.0-or-later

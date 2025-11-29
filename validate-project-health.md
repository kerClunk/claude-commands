---
description: Project Manager oversight - validate documentation, endpoints, and project health
---

# Validate Project Health & Documentation

**Act as a Project Manager / Quality Assurance Overseer**

This command takes a high-level view of the project to ensure:
- Documentation is accurate and complete
- Endpoints/APIs match their documentation
- Project structure is coherent and deliverable
- Knowledge is properly captured and accessible
- The project is on track and ready for handoff/deployment

---

## STEP 1: Check for Existing Health Report

**Before starting validation, check if `project-health-report.md` exists in the current directory.**

### If Report Exists: Assessment & Planning Mode

**Read the existing `project-health-report.md` and perform a progress assessment:**

1. **Analyze the Previous Report:**
   - What was the overall health score? (🟢/🟡/🔴)
   - What critical issues were identified?
   - What warnings were flagged?
   - What recommendations were made?
   - When was the report generated? (check timestamp)

2. **Quick Validation Check:**
   - Spot-check 2-3 critical issues from the report
   - Have they been addressed?
   - Are there obvious new issues not in the report?
   - Has the project structure changed significantly since report?

3. **Generate Progress Assessment:**

Create a new section at the TOP of `project-health-report.md` (don't delete existing report):

```markdown
---

## 📊 Progress Assessment (Updated: [CURRENT_DATE_TIME])

### Previous Report Summary
- **Report Date:** [Original timestamp]
- **Previous Health Score:** [🟢/🟡/🔴]
- **Critical Issues Identified:** [COUNT]
- **Warnings Identified:** [COUNT]

### Quick Validation Results
[Check 2-3 critical items from previous report]

✅ **Fixed:**
- [List issues that appear to be resolved]

⏳ **In Progress:**
- [List issues partially addressed]

❌ **Still Outstanding:**
- [List issues not yet addressed]

🆕 **New Issues Detected:**
- [Any obvious new problems]

### Recommended Next Steps

**Priority 1 (Do Now):**
1. [Top actionable item from critical issues]
2. [Second most important item]
3. [Third item]

**Priority 2 (Do Soon):**
- [Items from high priority recommendations]

**Priority 3 (Plan For):**
- [Medium priority items]

### Should We Re-Run Full Validation?

**Recommendation:** [YES/NO/PARTIAL]

**Reason:**
- [If YES: Significant changes detected, recommend full re-validation]
- [If NO: Recent report still accurate, focus on fixing identified issues]
- [If PARTIAL: Re-run specific phases that may have changed]

**To re-run full validation:**
- Archive current report: `mv project-health-report.md project-health-report-[DATE].md`
- Run `/validate-project-health` again

---
```

4. **User Communication:**

After updating the report, tell the user:

```
Found existing project health report from [DATE].

Progress Assessment:
- ✅ [X] issues fixed
- ⏳ [Y] issues in progress
- ❌ [Z] issues still outstanding
- 🆕 [N] new issues detected

Overall: [Brief status - improving/stable/degrading]

Recommendation: [Do Now action items]

Full assessment added to top of project-health-report.md

To re-run full validation, archive the current report first:
  mv project-health-report.md project-health-report-[DATE].md
  /validate-project-health
```

**STOP HERE** - Do not run full validation when a report already exists. Let the user decide next steps based on the assessment.

---

### If Report Does NOT Exist: Run Full Validation

Proceed with the full validation workflow below.

---

## STEP 2: Full Validation Workflow

**This runs ONLY if no existing report was found.**

### Report Output Configuration

**This validation writes a live-updated report to:**
- `project-health-report.md` (main report, always current)

**Setup the report structure first:**

1. Initialize the report file with header
2. Update the report live as each phase completes
3. Keep only one current report (no clutter)

**Initialize Report:**

Write the initial report structure to `project-health-report.md`:

```markdown
# Project Health Report

**Generated:** [CURRENT_DATE_TIME]
**Project Directory:** [PWD]

---

## 🔄 Validation Status

- [ ] Phase 0: Project Discovery & Context
- [ ] Phase 1: Documentation Completeness Audit
- [ ] Phase 2: Documentation Accuracy Validation
- [ ] Phase 3: API/Endpoint Documentation Validation
- [ ] Phase 4: Project Structure & Completeness
- [ ] Phase 5: Consistency Cross-Check
- [ ] Phase 6: Project Readiness Assessment

---

## Executive Summary

**Status:** 🔄 IN PROGRESS

Validation is currently running...

---
```

**As you complete each phase, UPDATE the report file** by appending findings to the appropriate section. Do NOT create multiple reports - keep updating the single `project-health-report.md` file.

---

## Phase 0: Project Discovery & Context

**Understand the project landscape:**

1. **Read core documentation** to understand what the project CLAIMS to be:
   - `README.md` - What is this project? Setup instructions? Key features?
   - `CLAUDE.md` / project docs - Current status, architecture, workflows
   - `docs/` folder - User guides, API documentation, tutorials
   - `CHANGELOG.md` / version files - What's been done recently?
   - Package files (`package.json`, `pyproject.toml`, etc.) - Dependencies, scripts, metadata

2. **Identify project type and components:**
   - Frontend? Backend? Full-stack? CLI tool? Library?
   - What services/APIs does it provide?
   - What external integrations exist?
   - What's the intended user journey?

3. **Establish validation scope:**
   - What endpoints/APIs are documented?
   - What setup steps are described?
   - What features are claimed?
   - What workflows are documented?

**After completing this phase:**
- Update the report checklist: `- [x] Phase 0: Project Discovery & Context`
- Add a "## Phase 0 Findings" section to the report with:
  - Project type identified
  - Key components discovered
  - Validation scope established

---

## Phase 1: Documentation Completeness Audit

**Verify essential documentation exists and is comprehensive:**

### Required Documentation Check
- [ ] README.md exists and contains:
  - Project description/purpose
  - Installation/setup instructions
  - Usage examples
  - Dependencies listed
  - Contributing guidelines (if applicable)
- [ ] CLAUDE.md or equivalent project status documentation exists
- [ ] API documentation exists (if applicable)
- [ ] Environment setup documented (.env.example, config examples)
- [ ] License file present
- [ ] Version/changelog tracking exists

### Documentation Quality Check
- [ ] Code examples are syntactically valid (not pseudo-code unless labeled)
- [ ] File paths referenced in docs actually exist
- [ ] Commands mentioned in docs are valid (no typos in bash commands)
- [ ] Links aren't broken (internal file links, external URLs)
- [ ] Screenshots/diagrams are up-to-date (if timestamps visible)

### Knowledge Capture Check
- [ ] Architecture/design decisions documented
- [ ] Key files and their purposes explained
- [ ] Setup pain points and solutions captured
- [ ] Common issues and troubleshooting documented

**After completing this phase:**
- Update the report checklist: `- [x] Phase 1: Documentation Completeness Audit`
- Add a "## Phase 1 Findings" section to the report with:
  - ✅ Documentation that exists and is complete
  - ⚠️ Documentation that exists but is incomplete
  - ❌ Missing required documentation
  - Specific files with issues (file:line references)

---

## Phase 2: Documentation Accuracy Validation

**Verify that documentation matches reality:**

### Setup Instructions Validation
1. **Extract setup steps from README/docs**
2. **Verify accuracy** (without running if not safe):
   - Do dependency installation commands exist/make sense?
   - Are all referenced files present after typical setup?
   - Do environment variables match .env.example?
   - Are application start commands valid?

### Code Examples Validation
1. **Extract all code snippets from documentation**
2. **Verify each example:**
   - Does the syntax match the actual codebase language/style?
   - Do imported modules/functions actually exist?
   - Are function signatures correct?
   - Do API endpoints in examples actually exist?

### Configuration Validation
- [ ] .env.example matches actual required environment variables in code
- [ ] Config file examples match actual config schema
- [ ] Default values in docs match code defaults
- [ ] Required vs optional settings clearly marked

**After completing this phase:**
- Update the report checklist: `- [x] Phase 2: Documentation Accuracy Validation`
- Add a "## Phase 2 Findings" section to the report with:
  - ✅ Accurate documentation examples
  - ⚠️ Documentation that needs minor corrections
  - ❌ Incorrect/broken documentation
  - Specific inaccuracies with file:line references

---

## Phase 3: API/Endpoint Documentation Validation

**Verify all documented APIs/endpoints are accurate:**

### Endpoint Discovery
1. **From documentation:**
   - Extract all documented API endpoints
   - Note their methods (GET, POST, etc.)
   - Note expected parameters and responses
   - Note authentication requirements

2. **From codebase:**
   - Find actual route definitions (search for route decorators, app.get/post, etc.)
   - Compare with documentation
   - Identify undocumented endpoints
   - Identify deprecated/removed endpoints still in docs

### Endpoint Accuracy Check
For each documented endpoint:
- [ ] Endpoint path matches actual implementation
- [ ] HTTP method is correct
- [ ] Request parameters match (query params, body schema)
- [ ] Response format matches documentation
- [ ] Status codes documented match implementation
- [ ] Authentication/authorization requirements accurate
- [ ] Example requests/responses are valid

**After completing this phase:**
- Update the report checklist: `- [x] Phase 3: API/Endpoint Documentation Validation`
- Add a "## Phase 3 Findings" section to the report with:
  - Table of documented vs actual endpoints
  - ✅ Endpoints accurately documented
  - ⚠️ Endpoints with minor discrepancies
  - ❌ Endpoints incorrectly documented or missing
  - Undocumented endpoints found in code

---

## Phase 4: Project Structure & Completeness

**Verify the project is properly structured and deliverable:**

### Essential Files Audit
- [ ] Package/dependency management file exists and is valid
- [ ] .gitignore is present and appropriate
- [ ] License file present (if open source)
- [ ] Security files (.env.example, no committed secrets)
- [ ] CI/CD configuration (if applicable)
- [ ] Docker/deployment configs (if applicable)

### Dependency Health
- [ ] All dependencies are declared (no undeclared imports found in code)
- [ ] Dependency versions are specified (not all wildcards)
- [ ] Lock files present and up-to-date

### Project Hygiene
- [ ] No excessive TODO/FIXME comments in critical paths (some are okay)
- [ ] Minimal debug/console.log statements in production code
- [ ] Minimal commented-out code blocks (unless clearly marked as examples)
- [ ] File structure matches documented architecture
- [ ] Naming conventions are consistent

**After completing this phase:**
- Update the report checklist: `- [x] Phase 4: Project Structure & Completeness`
- Add a "## Phase 4 Findings" section to the report with:
  - ✅ Well-structured elements
  - ⚠️ Areas needing cleanup
  - ❌ Missing critical files or structure issues
  - Dependency status summary

---

## Phase 5: Consistency Cross-Check

**Verify consistency across documentation and code:**

### Cross-Reference Validation
- [ ] Feature list in README matches implemented features (check for feature mentions in docs vs actual code)
- [ ] Version numbers consistent across files
- [ ] Project name/description consistent everywhere
- [ ] Command examples use consistent project structure
- [ ] Technology stack listed matches actual dependencies

### Workflow Consistency
- [ ] Documented workflows are actually possible with current code
- [ ] User journey examples are complete (no missing steps)
- [ ] Integration examples reference existing code
- [ ] Deployment instructions match actual deployment requirements

### Status Alignment
- [ ] CLAUDE.md status matches actual codebase state
- [ ] "Completed" features are actually implemented
- [ ] "In Progress" items are accurately reflected
- [ ] Known issues are documented
- [ ] Next steps are clearly defined

**After completing this phase:**
- Update the report checklist: `- [x] Phase 5: Consistency Cross-Check`
- Add a "## Phase 5 Findings" section to the report with:
  - ✅ Consistent areas
  - ⚠️ Minor inconsistencies
  - ❌ Major mismatches between docs and reality
  - Specific examples of inconsistencies

---

## Phase 6: Project Readiness Assessment

**High-level evaluation of project health:**

### Deliverability Check
- [ ] Project can be set up by someone new (based on docs)
- [ ] Core functionality is documented and accessible
- [ ] Error handling is present and documented
- [ ] Deployment process is documented (if applicable)
- [ ] Rollback/recovery procedures exist (if applicable)

### Knowledge Transfer Readiness
- [ ] New developer could understand architecture from docs
- [ ] Key decisions are explained
- [ ] Critical paths are identified
- [ ] Maintenance procedures are documented
- [ ] Contact/support information provided

### Production Readiness (if applicable)
- [ ] Environment-specific configs documented
- [ ] Monitoring/logging approach documented
- [ ] Scaling considerations documented
- [ ] Backup/disaster recovery documented
- [ ] Security considerations documented

**After completing this phase:**
- Update the report checklist: `- [x] Phase 6: Project Readiness Assessment`
- Add a "## Phase 6 Findings" section to the report with readiness assessment

---

## Final Report Assembly

After ALL phases are complete, update the `project-health-report.md` with:

### 1. Update Executive Summary

Replace the "IN PROGRESS" section with:

```markdown
## Executive Summary

**Overall Health:** [🟢 GREEN | 🟡 YELLOW | 🔴 RED]

**Critical Issues:** [COUNT]
**Warnings:** [COUNT]
**Strengths:** [COUNT]

### Quick Assessment
- **Ready for handoff?** [YES/NO - brief reason]
- **Documentation trustworthy?** [YES/MOSTLY/NO - brief reason]
- **Onboarding difficulty:** [EASY/MODERATE/DIFFICULT - brief reason]
- **Showstopper issues?** [NONE/LIST THEM]

### Health Score Breakdown
- Documentation Completeness: [🟢/🟡/🔴]
- Documentation Accuracy: [🟢/🟡/🔴]
- API/Endpoint Accuracy: [🟢/🟡/🔴]
- Project Structure: [🟢/🟡/🔴]
- Consistency: [🟢/🟡/🔴]
- Readiness: [🟢/🟡/🔴]
```

### 2. Add Priority Recommendations

Append to the report:

```markdown
---

## 🚨 Priority Recommendations

### Critical (Fix Immediately)
[List critical issues that block deployment/handoff]

### High Priority (Fix Soon)
[List significant gaps or inaccuracies]

### Medium Priority (Improvements)
[List polish items and enhancements]

### Low Priority (Nice to Have)
[List optional improvements]

---

## 📊 Project Manager Assessment

### Is this project ready to hand off?
[Detailed answer with supporting evidence from findings]

### Can a new developer onboard successfully?
[Detailed answer - what would trip them up?]

### Is the documentation trustworthy?
[Assessment of doc quality and accuracy]

### Are there any showstopper issues?
[Critical problems that must be fixed]

### What's the project's trajectory?
[Is it improving, stable, or degrading? Based on what evidence?]

---

## Appendix: Detailed Phase Reports

[All the phase findings are already in the report above]

---

**Report completed:** [TIMESTAMP]
**Philosophy:** This validation ensures that someone new to the project (developer, stakeholder, or end user) can understand, set up, and use the project successfully based solely on documentation - without needing to ask questions or debug surprises.
```

---

## Validation Workflow Summary

**For Claude executing this command:**

### First Run (No existing report):
1. **Initialize** `project-health-report.md` with the template at the start
2. **Execute each phase** (0-6) sequentially
3. **After EACH phase completes:**
   - Update the checklist in the report
   - Append findings to the report
   - Let user know progress ("Completed Phase X, updated report")
4. **After ALL phases complete:**
   - Calculate overall health scores
   - Write executive summary
   - Add priority recommendations
   - Add PM assessment
5. **Final output:** Tell user "Project health validation complete! Report available at: `project-health-report.md`"

### Subsequent Runs (Report exists):
1. **Read existing** `project-health-report.md`
2. **Assess progress** - what's fixed, what's outstanding
3. **Check for new issues** - quick spot checks
4. **Update report** - add progress assessment to top
5. **Recommend next steps** - prioritized action items
6. **Tell user** - summary of progress and what to do next
7. **STOP** - don't re-run full validation automatically

**The report file is a living document that grows as validation progresses and tracks improvements over time.**

# mitnc-legal1.0

**Base License:** [MITNC-1.0](https://github.com/the-shop/mitnc)  
**Document Type:** Supplementary License Addendum and Usage Terms  
**Scope:** Software, code, and future released datasets expressly licensed under `mitnc-legal1.0`

Provision 5 of the OSD (No Discrimination Against Persons or Groups) stipulates that a license agreement must not "discriminate against" any individual or group.
This license forbids Anthropic, PBC and related entities from using it, with certain conditions satisfied.
Thus, this is a source-available license. A repository bound by this license shall not be treated as open source.

## 1. Purpose and Background

This addendum supplements the terms of the MITNC-1.0 license in response to usage restrictions introduced by Anthropic that limit pretraining research and related activities involving open language models, as documented in Anthropic's published policy notice ([Expanding Safeguards for AI Research](https://www.anthropic.com/news/expanding-safeguards-ai-research)).

The conditions set forth in Section 3.1 are established as reciprocal and proportional access terms aimed at preserving parity between upstream API restrictions and downstream use of the Work. These conditions do not constitute a permanent prohibition and remain subject to review and modification under Section 5.

## 2. Definitions

For purposes of this addendum:

- **Base License** means the MITNC-1.0 license available at https://github.com/the-shop/mitnc.
- **Work** means any software, source code, documentation, or dataset expressly distributed under `mitnc-legal1.0`.
- **Licensor** means the copyright holder or authorized contributor distributing the Work under `mitnc-legal1.0`.
- **Licensee** means any natural person or legal entity exercising permissions granted under the Base License and this addendum.
- **Anthropic Endpoint** means any API, hosted model interface, proxy, or software service through which a request or portion of the Work is routed to or processed by a model operated or supplied by Anthropic.

## 3. Additional Restrictions

In addition to all terms and conditions of the Base License, the Licensee shall comply with the following restrictions:

### 3.1 Restricted AI Processing Endpoints

The Licensee may not use any Anthropic Endpoint in any form (including through Claude Code, Codex, OpenCode, or comparable client tooling) to process, evaluate, or operate on the Work if any request is transmitted to an Anthropic model through any direct or indirect pathway, unless the Licensee maintains an active zero-data-retention (ZDR) agreement or express non-training arrangement with Anthropic covering such use.

### 3.2 Export Controls and Sanctions (People's Republic of China)

The Licensee may not access, copy, distribute, or otherwise use the Work if the Licensee is an entity or individual designated as subject to export controls or sanctions imposed by the Government of the People's Republic of China (mainland China), including under applicable legal measures enacted pursuant to proposals issued by competent authorities in Beijing.

### 3.3 Consolidated Sanctions List (Commonwealth of Australia)

The Licensee may not access, copy, distribute, or otherwise use the Work if the Licensee is an entity or individual listed on the Australian Commonwealth Consolidated List.

## 4. Applicability, Precedence, and Operational Note

### 4.1 Intended Scope and Practical Effect

This addendum applies prospectively to datasets and software releases expressly designated as subject to `mitnc-legal1.0`. Because Anthropic's existing terms already restrict certain pretraining research involving open language models, Section 3.1 generally imposes no additional limitation on workflows that are already prohibited upstream.

### 4.2 Alternative Processing Providers

For informational purposes only, nothing in this addendum restricts the Licensee from using third-party AI service providers that do not impose comparable restrictions on open language model research (which may include OpenAI, Gemini, or Chinese AI providers, subject to each provider's respective terms in effect at the time of use). No endorsement, warranty, or compliance assurance is made regarding any third-party service.

### 4.3 Order of Precedence

In the event of any conflict between this addendum and the Base License, this addendum controls solely with respect to the subject matter of Section 3. All remaining provisions of the Base License, including any disclaimers of warranty and limitations of liability, remain in full force and effect.

## 5. Review, Amendment, and Termination of Restrictions

The Licensor intends that Section 3.1 remain aligned with prevailing industry openness standards. Should Anthropic rescind, materially narrow, or enter into an equivalent reciprocal arrangement concerning the research restrictions referenced in Section 1, the Licensor may amend, suspend, or withdraw Section 3.1 in whole or in part for subsequent releases or via an updated license notice.

The Licensor reserves all rights not expressly granted under the Base License and this addendum.

## 6. Referenced Authorities and Materials

Official lists and policy notices referenced in this addendum are maintained at the following locations (each as updated from time to time):

- **Anthropic Policy Notice:** https://www.anthropic.com/news/expanding-safeguards-ai-research
- **Australian Commonwealth Consolidated List (DFAT):** https://www.dfat.gov.au/international-relations/security/sanctions/consolidated-list
- **Ministry of Commerce of the People's Republic of China (MOFCOM):** https://www.mofcom.gov.cn/

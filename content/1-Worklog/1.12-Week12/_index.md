---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Week 12 Worklog - Verifying the Plant Disease Demo

**Project:** Tomato leaf disease detection on AWS  
**Period:** November 30–December 4, 2026

### Week Objectives:
- Confirm that the deployed tomato-leaf demo still uses the intended model artifacts and container release.
- Review the browser-to-API flow and the operational notes needed to reproduce the single-EC2 deployment.
- Bring the project evidence, cost summary, and workshop instructions into agreement before final review.

### Tasks completed this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Compare the documented EC2 release with the API and frontend image digests; check that the model checkpoint and class-map hashes refer to the same release. | 30/11/2026 | 30/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | Walk through the real-model `/health` and `/predict` checks, then review the image-upload and Grad-CAM++ flow shown by the web interface. | 01/12/2026 | 01/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | Review container logs, host memory and disk metrics, CORS origins, and the EC2 restart notes; record which checks apply to this HTTP demo. | 02/12/2026 | 02/12/2026 | https://cloudjourney.awsstudygroup.com/3-operate/ |
| 5 | Align the architecture and deployment chapters with the actual two-container, single-host setup, and organize screenshots that show the running application and inference response. | 03/12/2026 | 03/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | Reconcile the project overview and proposal cost table, then prepare a short demonstration outline covering model limits, manual release steps, and recovery. | 04/12/2026 | 04/12/2026 | https://cloudjourney.awsstudygroup.com/ |

### Achievements:
- Consolidated the release identity for the EC2 demo across the container digests, MobileNetV3 checkpoint, and class map.
- Connected the user-facing image submission path to the backend prediction and explanation endpoints in the acceptance notes.
- Clarified what CloudWatch logs and host metrics show, and documented the limits of a single-host HTTP deployment.
- Updated the report evidence and cost descriptions so the proposal, overview, and workshop tell the same project story.

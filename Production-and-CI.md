# AWS production and CI

DISHA 8.2 has one persistent release environment, AWS Sydney (`ap-southeast-2`). Build and acceptance tests use isolated GitHub Actions runners.

## Release path

```mermaid
flowchart TD
    A["Current main commit"] --> B["Required CI checks"]
    B --> C{"Release requested?"}
    C -->|"Yes"| D["Publish tested artifacts to AWS"]
    C -->|"No"| E["Verify existing production"]
    D --> F["Verify ECS and website"]
    F --> G["Record outcome or restore known-good revisions"]
```

1. GitHub Actions validates checkout, Agentic Pay, n8n in regular and queue modes, the website build, and Android candidate APK and contract tests. Required jobs must pass.
2. Eligible changes in deployed source directories on `main` can request a release. An authorized manual workflow dispatch can also request one. `PROD_RELEASE_ENABLED=false` pauses publication. Verify-only runs authenticate and inspect AWS without publishing artifacts.
3. GitHub OIDC supplies short-lived credentials to the repository’s branch-bound AWS release role. The release job publishes the tested images to ECR and updates ECS tasks by immutable digest. It uploads the tested website artifact to S3 and waits for CloudFront invalidation.
4. Confirm deployed task and image digests, target health and the website release marker. Check the live site against the tested artifact. Record the GitHub commit, workflow result, and live release identifiers separately.

## Production snapshot · 29 November 2026 (IST)

| Surface | Verified state |
|---|---|
| Checkout, Agentic Pay and n8n | Each ECS service had its one desired task running |
| Website | CloudFront deployed. S3 recorded release `2f61703` |
| GitHub Actions | Run `46254128431` on `7e56db3` passed CI and AWS verification. The artifact publication step was skipped on this run |
| Android observer | Candidate APK and contract tests passed in CI. A live cloud Android observer still needs independent verification |

## Failed checks and recovery

Start with the failing job and exact SHA. Identify the failed assertion, preserve the authentication and release gates, make a focused fix on a branch, and rerun the relevant tests. A deployment check that shows skipped did not publish a release.

The release script attempts to restore previous ECS task definitions and website objects after ordinary failures. Database migrations require their own recovery plan and restoration verification. Record the rollback result and confirm live state after recovery.

[Latest verified run](https://github.com/Tashima-Tarsh/DISHA8.2/actions/runs/46254128431) · [Production workflow](https://github.com/Tashima-Tarsh/DISHA8.2/blob/main/.github/workflows/production-ci.yml) · [Release script](https://github.com/Tashima-Tarsh/DISHA8.2/blob/main/ops/release-production.sh) · [Verification script](https://github.com/Tashima-Tarsh/DISHA8.2/blob/main/ops/verify-production.sh)

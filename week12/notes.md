# Week 12 n8n routing

Team members: Andy Le

Supported test result including route and message: PASS. ?supported=yes returned route AUTO_ANSWER and message "Demo only: Follow the approved campus Wi-Fi guide." The true branch ran and the Auto Reply output matched.

Unsupported test result including route and message: PASS. ?supported=no returned route HUMAN_REVIEW and message "I cannot verify this answer. Please contact campus IT." The false branch ran and the Human Help output matched.

If routing failed, the first setting we would check: The Supported node condition. The left value has to be in Expression mode and read exactly {{ $json.query.supported }}. During the build, n8n auto-closed the braces and added an extra }}.

One improvement for our CampusConnect MVP: Send the real source-check decision from the CampusConnect app to the webhook instead of typing yes or no in the URL.

# Week 12 n8n routing

Team members: Andy Le

Supported test result including route and message: With supported set to yes in the Test URL, it returned route AUTO_ANSWER and message "Demo only: Follow the approved campus Wi-Fi guide." The true branch ran and the Auto Reply output matched the browser response.

Unsupported test result including route and message: With supported set to no in the Test URL, it returned route HUMAN_REVIEW and message "I cannot verify this answer. Please contact campus IT." The false branch ran and the Human Help output matched the browser response.

If routing failed, the first setting we would check: The Supported node condition. The left value has to be in Expression mode and read exactly {{ $json.query.supported }}, with String > is equal to and a lowercase yes on the right. When I typed the expression, n8n auto-closed the braces and added an extra }}, so this is the easiest place to make a mistake.

One improvement for our CampusConnect MVP: Have the CampusConnect app send its own support decision to the webhook instead of typing yes or no in the URL by hand.

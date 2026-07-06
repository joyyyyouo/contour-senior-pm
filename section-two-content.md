# The key design decisions you made, and why
1. Flipped the Funnel (Value-First vs. Payment-First): Instead of immediately hitting users with a Stripe paywall right after clicking the email link, we capture their post-trial momentum. Users complete account setup when their intent is highest, building psychological investment before opening their wallets.
2. Introduced an Upfront Persona Split: We bifurcated the onboarding path into separate "Student" and "Guardian" tracks. This routes the user to a tailored form based on who is sitting at the keyboard, solving a massive administrative headache in B2C EdTech.
3. Deferred MFA to a 7-Day Grace Period: We pulled MFA out of the mandatory initial onboarding sequence and transformed it into a persistent, dismissible top banner inside the portal.
4. Gamified Learning Goals inside the Portal: Rather than treating "Learning Goals" as a boring administrative field in an upfront form, we brought it into the dashboard as an interactive "unlock mechanism" for their first lesson.

# What you considered and discarded, and why.
1. Discarded: Mandatory MFA Prior to Portal Access. Why: Requiring third-party authenticator apps (scanning QR codes, copying secret keys) right before or immediately after checking out creates massive cognitive load and leads to drop-offs. Forcing this upfront protects security at the absolute expense of activation metrics and support ticket volumes.

2. Discarded: An Embedded, Single-Page Form for Everything. Why: Shoving user details, trial surveys, learning goals, and parent contact information into one giant form causes extreme form fatigue. We discarded this in favor of a progressive, chunked multi-step stepper that only shows relevant fields based on the persona.

# The one thing you did to elevate the experience, rather than just stitch three flows together
Transforming "Learning Goals" into a Gamified Feature Unlock.

Instead of treating the "Learning Goals" questionnaire as just another administrative form to fill out before payment, I pulled it into the core Student Portal dashboard as an interactive "unlock mechanism" for their first lesson.

When students first land in the portal, a clean, high-energy overlay appears: "Let's tailor this year to you. Tell us your goals to unlock your first lesson!"

Crucially, to protect the immediate "time-to-value" loop right after payment, this modal is fully minimizable. If a student isn't ready to answer, they can close it and explore their dashboard. However, the specific subject tile retains a pulsing, incomplete status badge. The form is only strictly required when they try to click and launch Lesson 1. This completely flips the psychological dynamic: we change a tedious upfront data-collection chore into a rewarding, native step of their learning progression.

# Where you used AI in your process: where it helped, and where you overruled it
Where AI Helped: The AI was highly effective at taking the initial UX blueprint and rapidly generating structured component specs, detailing clear user journeys for both personas, and mapping out the data flows required to pass session states across a hosted Stripe infrastructure.

Where I Overruled the AI: The AI originally proposed a strict, security-first architecture that placed MFA right before the checkout flow to secure financial details. I overruled this design direction because it ignored B2C consumer psychology. In a growth funnel, pushing high friction (like setting up an authenticator app) right next to a checkout page destroys conversion rates. I steered the direction back to a commercial-first mindset—prioritizing seamless payment routing and using an in-portal 7-day grace period for account security instead.
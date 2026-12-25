# Example of a bad unpack (and why)

This is what most people get when they ask an AI "should I build Slack alerts for schedule changes?" It sounds thorough, but it pushes the builder into a build with nothing underneath it. Compare it with `good-build-instead.md`, which handles the same idea.

---

> Great idea! Slack alerts could be a real game-changer for your users. 🚀
>
> **Problem statement:** Users need real-time notifications to stay informed about schedule changes.
>
> **Target users:** Busy parents, coaches, and players.
>
> **Evidence:**
> - Studies show 68% of parents miss at least one schedule change per season
> - Slack has over 30 million daily active users
> - Competitors like TeamSnap offer notifications
> - Two coaches requested it
>
> **Jobs to be done:** When my schedule changes, I want to be notified instantly, so I can plan accordingly.
>
> **Assumptions:** Users use Slack. Users want notifications. Notifications are valuable.
>
> **Recommendation:** Build it! Start with these features:
> 1. Slack OAuth integration
> 2. Customizable alert rules
> 3. Daily digest option
> 4. Email fallback
>
> **Questions to consider:** What's your monetization strategy? Have you considered SMS? What about push notifications? Microsoft Teams? Have you done a competitive analysis? What's your TAM?
>
> Let me know if you want me to start building!

---

## What's wrong with it

1. **It agrees before it thinks.** "Great idea!" in the first line. The builder learns nothing they didn't already believe.
2. **It invents evidence.** "68% of parents" is made up. Slack's user count and a competitor's feature are not evidence that *these* families have *this* problem. The only real evidence (two coaches asked) is buried and treated the same as the fabrications.
3. **The "problem" is just the solution reworded.** "Users need notifications" restates the idea. It never asks whether families actually miss changes, or whether the real pain is the coach's busywork.
4. **"Users" is not a person.** "Busy parents, coaches, and players" is everyone, which means it's no one.
5. **Every assumption is treated as equal.** Nothing is ranked, and the one that would sink the idea (families don't use Slack) gets no mention.
6. **It decides for the builder.** "Build it!" with no sign of how sure it is, plus a feature list, skips the person's judgment and jumps straight to a solution design that isn't its job.
7. **It buries the person in questions.** Seven questions, most of them irrelevant to the decision. The good version asks three, each picked because the answer would change the recommendation.
8. **It uses jargon.** "Jobs to be done" and "TAM" add vocabulary, not insight.
9. **There's no clear next step.** No reasoned call, no word on how sure it is, and no ready-to-paste build prompt.

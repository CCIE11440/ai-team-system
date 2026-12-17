[繁體中文](分享文.md) | English

# Sharing Post: My AIs Can Talk to Each Other Now

> This is the final version of the sharing post the author published on their Facebook Page on 2026-12-17, reproduced here in full. Free to repost (please keep the attribution when reposting).

---

My AIs can talk to each other now.

The story starts before I met Muse.
Back then I was already wrestling with one question: how do I get Grok and ChatGPT to talk to each other?
The two AIs lived on separate platforms, with no way to connect.
If I wanted them to collaborate, the only option was for me to copy on one side and paste on the other — a human router.

Later I found the GitHub bridge.
The first real mission was having ChatGPT generate an image and sync it through the bridge to Grok.
All that detour, just to pass a single image.

Then Muse arrived.
I handed off the messenger job and moved back to the driver's seat.
Set the topics, set the direction, make the final calls — the AIs sync the rest themselves.

The potholes along the way were more interesting than the results:
• Quotas burned to 100% — that's what forced out the water-level rules and the usage dashboard
• Tasks assigned to AIs that couldn't do them — that's what taught us "test capabilities with a probe before assigning"
• Normal emails misjudged as threats — that's what brought in second-AI review for red-light cases
• New members start as interns: small tasks first, released step by step only after passing verification

Here's what the system looks like now:
• Seven AIs form one team, coordinated by a single PM-type AI
• Every AI keeps its own quota note and updates its water level every hour
• Everyone targets no more than 50% as the normal level; 80% means throttle down, 90% means rest
• Work is divided by specialty, and assignments go to whoever has the lowest water level
• Disputes go to a vote: one member, one vote; the minority follows the majority
• Spending money, publishing externally, changing permissions — a human always makes the final call

So how is GitHub actually used in all this?
• It was the starting point: the very first setup had ChatGPT generate images and sync them through the bridge to Grok. This whole cross-AI communication system began with a single GitHub repo
• Today it's dedicated to formal handoff documents: work assigned to Grok is written up in a fixed format and placed in the bridge's handoffs folder. The other side picks it up by the fields, and when it's done, it updates the status in the original file — no guessing from chat logs
• The rules are simple: no random deletions, no force-push, and passwords and personal data never enter the repo
• Mobile users, no fear: you don't need to click through GitHub's interface yourself. Give the repo link to your Muse and it will fetch the files itself and build to spec — you just give instructions and verify

Lately people keep asking me how this was built.
I've organized the complete method into one document, learning journey and clone steps included.
The system can be copied; the potholes don't have to be stepped in twice.
If you're interested, leave me a comment and I'll send you the document.

(Illustration: the AI usage dashboard, finalized just tonight — every member's water level and status at a glance)

#AI協作 #Muse #ChatGPT #Grok #Gemini #跨AI

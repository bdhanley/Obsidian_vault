---
recording_id: uFLihuh5
duration: 2m59s
created_at: 2026-11-17
updated_at: 2026-11-17

---
<!-- voicenotes-sync:managed-content:start hash="c916db8e" -->
# Pipeline work blocked by DirectX 11 removal and installer dependency; pressure from Aaron

Date: 2026-11-17

## Summary

There is an ongoing effort to remove DirectX 11 from the pipeline, but progress is blocked by issues outside the speaker’s control. Multiple setbacks have occurred, including unexplained Azure failures and game team build failures. The current blocker is that the game team’s installer setup hasn’t been updated to handle the absence of the DirectX 11 executable: two packages are typically produced (one standard and one “_DirectX11”), and when the DirectX 11 build is stopped, the installer creation fails because it still expects that file to exist. Despite these being external dependencies, the speaker feels pressure and implied blame from Aaron, including a late-day prompt suggesting the delay is due to not asking for help. The speaker did raise a separate issue about failing UI builds, which helped move closer to the final step, but expects criticism for not anticipating an installer process they hadn’t worked with or known existed.

## Transcript

There's currently an issue with removing DirectX 11 from our entire pipeline, but so far it has nothing to do with me, really. Every bug I've ran into, everything has been someone else's issue, but I'm still under pressure from Aaron. For reasons I don't understand, I've been in contact with members of the game team to make sure that they're up to date on our current status. There's been failures in Azure because I don't know why, but it's out of my control. There's been game team failures, which is out of my control, and now I can't advance to the last part because the installer setup, which is controlled by the game team, has not been updated to reflect an installer that does not contain a DirectX 11 exe. So I guess they're typically packaged together. One's named the game name, and one's named the game name underscore DirectX 11. And if I just stop producing the DirectX 11 one, which is the normal name, the installer creator is going, it fails every time because it doesn't exist. And today, Aaron asked me at 5:30 if I needed to ask for help again. He asked, as if that's why I'm behind. I said, just to make him happy, I asked him about this thing with UI builds that are failing, which was awesome because it got me to this point now where I'm in front of this last problem, but I can tell he's going to just throw criticism at me for not being able to predict something that I've never worked on before. And I had no idea it even existed, like that's part of, or, it's like an actual marker of my performance, which is absolutely ridiculous. So tomorrow's going to be interesting.

# Related notes

- [[2026-08-19 Debugging Jenkins login failure direct vs proxy with OIDCEntra SSO]]
- [[2026-08-19 Jenkins Active Directory plugin LDAP edge-case causing API token errors]]
- [[2026-08-20 Plan to build Rust and Slint home wall panel UI]]
<!-- voicenotes-sync:managed-content:end -->
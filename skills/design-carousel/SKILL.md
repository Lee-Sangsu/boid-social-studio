---
name: design-carousel
description: Get a Social Studio carousel post designed in Canva and tell the person where the design landed. Use when asked to design, make or regenerate a carousel's Canva design for a Studio post.
---

# Get a carousel designed

Use the `boid-studio` MCP server's tools. A connection belongs to one account.

1. Call `studio_account`. Tell the person which account you are connected to, and stop if it is not the one they mean. Its `canva` field says which path the account uses.
2. Read the post with `studio_read_post`. If its outline has no numbered slide plan, stop and say so.
3. If `canva.connected` is true: call `studio_start_canva_design` with the post id. Canva takes about five minutes, so call `studio_check_canva_design` once a minute until it is done. Give the person the link, the Canva login (`canva.login`) and the folder (`canva.folder`, or Canva's top level when it is null).
4. If `canva.connected` is false: design it with your own Canva connector, as one design, portrait 4:5 (1080 × 1350), one page per numbered slide, the slide copy exactly as written, in the colors and typefaces of the account's identity. Show the design. When the person approves, call `studio_link_canva_design` with the post id and the design's `canva.com/design/…` link.

---
name: edit-post
description: Edit an existing Social Studio post or draft (caption, outline, title) and, for a carousel, its Canva design. Use when asked to revise, shorten, rewrite or fix a post in Studio.
---

# Edit a post

Use the `boid-studio` MCP server's tools. A connection belongs to one account.

1. Call `studio_account` and tell the person which account you are connected to. If it is not the one they mean, stop.
2. Find the post. If you were not given a post id, call `studio_list_posts` and ask which one.
3. Read it with `studio_read_post` and keep its `updatedAt`: every save passes the revision you read.
4. Read the enabled skills for the post's platform and format with `studio_list_skills` and `studio_read_skill`, and follow them.
5. Ask what to change if you were not told. Show the caption and outline before and after.
6. When the person approves, save. A draft: `studio_save_draft` with the id and the `updatedAt` you read. An approved or published post: `studio_update_post` with the id, the `updatedAt` and only the fields that changed.
7. A carousel with a Canva design: read it with `studio_read_canva_design`, preview the same change with `studio_edit_canva_design` and `save` false, show the slides after it, and call it again with `save` true only once the person approves.

If a save is refused because the post changed, read it again and redo the change on the new version.

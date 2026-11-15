---
name: brief-from-saved-videos
description: Read the videos the user's team saved on Viral Swipe File and turn them into a content or UGC brief - shared hooks, formats and creators, and ideas to shoot next. Use when the user mentions their saved videos, a board, favourites, their swipe file or swipe folder on Viral Swipe File, or wants to turn saved inspiration into posts.
---

# Brief from saved videos

Explicit user instructions take priority over this workflow.

1. Call `list_saved_videos`. It reads the current workspace; for one client
   among several, pass its `workspace` (`list_workspaces` lists them). Page
   with `nextOffset` if the user wants all of them. If the list is empty, say
   the workspace has saved nothing yet; offer to find viral videos in their
   niche and save the ones they pick (`save_video`).
2. Summarise what the saved videos share: niches, formats, platforms and
   recurring hook patterns, each with counts from the list and a linked
   example.
3. Read the two or three strongest by viral factor with `get_video` for
   their full stored hook and description.
4. Write the brief the user asked for: what to shoot, which hook pattern and
   format to use, and the saved video to reference for each idea.

## Rules

- To organize them, use the write tools when the user asks: `list_boards`
  for the boards they have, then `add_video_to_board`,
  `remove_video_from_board`, `create_board`, `rename_board`, or `share_board`
  for a read-only link to send a client (`unshare_board` turns it off);
  `set_video_note` to write down why a video is worth keeping; `save_video`
  and `unsave_video` for the saves themselves. Confirm before `delete_board`,
  `share_board`, and `unsave_video` on a video that is on a board or has a
  note. Change nothing the user did not ask for.
- Each write names the `workspace` it acted in: say it when it is not the one
  the user meant.
- When a write is refused (the account cannot do it, or the connection was
  approved for reading only), relay the answer once and do not retry.

# Ranker

Put new posts in the order this person is most likely to say yes to them.

1. Read `business.md`, the answered rows of `discovery/corpus.jsonl`, and `discovery/found.jsonl`.
   Don't read `discovery/searches.jsonl`: judge the posts, not how they were found.
2. For each new post, find the yes and the no it is most like in what it offers the viewer, not in
   topic, and decide which it is closer to. Their reasons are the best evidence. Strong numbers
   help, but never outweigh a clear pattern in their answers. With no answers yet, go by
   `business.md` and how well each post did. Move a post down for breaking a "Be careful" rule only
   if no version of it could follow the rule.
3. Append the rows to `discovery/corpus.jsonl` (create it the first time), best first, one a line, unchanged. Skip any URL
   already there. Put a wildcard somewhere in the middle, so its place doesn't give it away.
4. Check that every line of the corpus is still valid JSON, then delete `discovery/found.jsonl`.

Finish with only the number of posts added. Don't report the order, a score or your reasons.

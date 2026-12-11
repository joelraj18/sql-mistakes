---
# Copy this file to _problems/NNNN-problem-slug.md, using the zero-padded
# problem number (for example 0175-combine-two-tables.md), and fill it in.
# Lines starting with # are comments: delete the ones you don't need.

number: 0
title: Problem Title
leetcode: https://leetcode.com/problems/problem-slug/
difficulty: Easy        # Easy, Medium or Hard
topics: [Join]
dialect: MySQL

# One entry per attempt, oldest first.
attempts:
  - verdict: Wrong Answer   # Not run, Runtime Error, Wrong Answer, Time Limit Exceeded or Accepted
    # Screenshots go in assets/images/problems/NNNN/.
    screenshot: /assets/images/problems/NNNN/attempt-1.webp
    # Other screenshots of the same attempt, shown under a toggle below the
    # first one. Captions are plain text.
    # more_screenshots:
    #   - src: /assets/images/problems/NNNN/attempt-1-run-again.webp
    #     caption: The same query run a second time.
    query: |
      SELECT ...
    # error: "The exact error message"
    # result: What it returned, compared with what was expected.
    # note: Anything else worth knowing, in Markdown.
    mistakes:
      - type: output-header-as-column   # An id from _data/mistake_types.yml
        code: SELECT ...                # What was written
        why: Why it's wrong, in Markdown.
        fix: SELECT ...                 # What it should be

  - verdict: Accepted
    screenshot: /assets/images/problems/NNNN/attempt-2.webp
    query: |
      SELECT ...
    result: Passed.

solution: |
  SELECT ...
solution_note: |
  Why it works, in Markdown.

# Optional: reference material from _data/references.yml.
# references:
#   - id: sql-joins
#     highlight: inner      # A join id from _data/joins.yml to mark
#     note: How it applies to this problem.

# Optional: rules that aren't a mistake type.
# tips:
#   - A short rule, in Markdown.
---

The problem statement and example tables, in Markdown.

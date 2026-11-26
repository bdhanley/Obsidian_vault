<%* 
let date = tp.date.now("MMMM-YYYY");
tR += "---" %>
created_at: <% tp.date.now() %>
updated_at: <% tp.date.now() %>
tags:
    - Journal
    - <% date %>
---
## Goals


## Plans


## Ongoing


## Dont Forget


## Random Notes
<%* await tp.file.move("Journals/" + tp.file.title) %>
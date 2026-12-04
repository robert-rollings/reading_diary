---
title: <% tp.file.title %>
author: "[[]]"
year: <% tp.date.now("YYYY") %>
month: <% tp.date.now("M") %>
series: 
series_number: 
parent_series: 
parent_series_number: 
rating: 
started: <% tp.date.now("YYYY-MM-DD") %>
finished: 
tags: []
---
<%*
await tp.file.move(`diary/entries/${tp.date.now("YYYY")}/${tp.file.title}`);
%>


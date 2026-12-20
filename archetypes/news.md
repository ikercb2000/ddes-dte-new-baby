+++
title = '{{ replaceRE `^\d{4}-\d{2}-\d{2}-` "" .File.ContentBaseName | replaceRE "-" " " | strings.FirstUpper }}'
date = {{ now.Format "2006-01-02" }}
author = 'DDES DTE'
description = 'One or two sentences summarising the news. Used by search engines and link previews.'
+++

Opening paragraph: what happened and why it matters. It is shown as the summary.

<!--more-->

## A short heading

The rest of the article. See README.md for links and images.

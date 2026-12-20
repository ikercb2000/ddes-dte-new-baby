+++
title = 'Biography: {{ replace .File.ContentBaseName "-" " " | title }}'
date = {{ now.Format "2006-01-02" }}
author = '{{ replace .File.ContentBaseName "-" " " | title }}'
type = 'profile'
cohort = {{ path.Base .File.Dir }}
description = 'One line on your research interests, shown on the People page.'
# Optional: delete the # at the start of the lines you want to use.
# photo = 'img/people/{{ .File.ContentBaseName }}.jpg'
# photoCropTop = 8
# website = 'https://example.com/'
# linkedin = 'https://www.linkedin.com/in/your-profile'
# scholar = 'https://scholar.google.com/citations?user=...'
+++

Hi! I'm ..., a PhD student in Data-Driven Engineering and Sciences at the University of Bristol. I'm interested in ...

My background ...

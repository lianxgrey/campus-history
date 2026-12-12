---
# Change these five lines as soon as you copy this starter.
title: History of the Anthropology Department
author: Lian Warner
category: Starter Essay                  # change to a category from the student guide
header-image: sample-archive-photo.jpg   # the filename of your own image
header-caption: Replace with where your header image came from. Plain text only, no links.

# Fill these in later, once your research is under way.
card-description: Replace this with two sentences that summarize the story your essay tells and why it matters.
start:                                   # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---


In 1927, President James Zimmerman founded the UNM Anthropology department. At the time, they offered 3 courses: General Anthropology, American Anthropology, and Social Anthropology. The department would later go on to expand the scope of the courses they offered and the program became a center for anthropological education, research, and public engagement in New Mexico.

In 1932, the Museum of Anthropology became one of Albuquerque's first public museums. As the department continued to grow, it welcomed one of the first female anthropology professors in the United States in 1935, Dr. Florence Hawley Ellis.

In 1961 the Anthropology Department began moving into the university's former Student Union building. The new space provided room for artifact collections, museum displays, and expanded classroom instruction. Its former ballroom was even converted into a classroom capable of seating up to 600 students, allowing it to serve both the department's growing academic needs and its expanding museum collections.

Further development took place in 1972, when renovations and an expansion of the Anthropology Museum were completed. Supported by donations, the museum became known as the Maxwell Museum of Anthropology. It also developed a volunteer program that operated a small gift shop, acting as a way to support the museum while also connecting with the general public. In 1973, the Maxwell Museum received its first accreditation from the American Association of Museums, recognizing its growing institutional presence and professional standards.

In 1975, the department developed four major subfields, each with associated undergraduate and graduate programs: Archaeology, Biological Anthropology, Ethnology, and Linguistic Anthropology. These areas provided students with opportunities to examine humanity through different approaches, ranging from ancient civilizations and cultural traditions to human biology and language.

The department's academic structure continued to evolve over the following decades. The changes included the following; Human Evolutionary Ecology was added as a fifth subfield in 1992, In 1996, Linguistic Anthropology merged into Ethnology, and in 2007, Biological Anthropology and Human Evolutionary Ecology combined to form Evolutionary Anthropology. These changes allowed for a broader development of anthropological research and increasingly the interdisciplinary nature of the field. Today, the department's three primary subfields are Archaeology, Ethnology, and Evolutionary Anthropology.

In 1982, the University of New Mexico's Anthropology Department was ranked among the top ten anthropology programs in the United States by the National Academy of Sciences. This recognition highlighted the department's contributions to academic research and its importance within the broader field.



{% assign images =
"sample-archive-photo.jpg,
sample-second-photo.jpg,
sample-primary-source.jpg" | split: ','
%}

{% assign headers =
"Replace with a short slide title,
Replace with a short slide title,
Replace with a short slide title" | split: ','
%}

{% assign captions =
"Replace this caption. Explain what this slide shows and why it matters. Center for Southwest Research, collection name, box number.|
Replace this caption. Every slide needs one. Center for Southwest Research, collection name, box number.|
Replace this caption. Plain text only in carousels, so spell out the source instead of linking. Center for Southwest Research, collection name, box number." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

Delete the carousel if you do not have a set of images that works this way. Three related photographs, a series of floor plans, or a run of newspaper clippings are all good candidates. Two images that need to be compared directly are usually better as a pair than as a carousel.


{% capture bibliography %}
-https://anthropology.unm.edu/about-us/department-timeline.html
-https://anthropology.unm.edu/about-us/history.html
-University of New Mexico. Dept. of Facility Planning Records, Box 1. Center for Southwest Research, University Libraries, University of New Mexico
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}

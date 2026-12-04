---
layout: single
title: "Assignment 3: Mapping Catholic Education in California, 1921"
date: 2026-12-03
---

## Introduction

When we were first introduced to this assignment, I had never really considered how people found information before the existence of search engines. Today, if I wanted to find a school in California, I would simply look it up on Google Maps. In 1921, however, I would have had to do a little more reading.

I chose the [1921 Directory of Catholic Colleges and Schools](https://archive.org/details/DirectoryCatholicCollegesSchools1921/page/n3/mode/2up) partly because I knew very little about the history of Catholic education in the United States. I was familiar with the idea of religious education, but I had never considered studying religion from a geographical perspective. The directory presented an opportunity to do exactly that, without necessarily studying religious beliefs themselves.

What I also appreciated about this source was that it contained information that a modern Google Maps search would not necessarily provide. It recorded not only where institutions were located but also how many students they educated, the levels of education they offered, and whether they served boys or girls. With this information, I could produce a map that went beyond placing dots on California. I could begin to examine how Catholic education was organized in 1921 and whether its geographical distribution differed according to institution type, student population, and gender.

## Historical Source

The 1921 Directory of Catholic Colleges and Schools was compiled by the Department of Education of the National Catholic Welfare Conference in Washington, D.C. It provides a detailed account of Catholic educational institutions across the United States, ranging from elementary schools to universities and religious training institutions. In addition to their names and addresses, the directory records information about teaching staff, religious orders, educational divisions, and student enrollment.

As much as I would have liked to explore the entire country, I decided to be slightly more realistic and limit my project to California. This allowed me to work with a variety of educational institutions across different cities and towns without having to go through the entire publication.

However, selecting the California section did not necessarily mean that I was working exclusively with California. On page 48, I came across St. Mary's Academy in Reno, Nevada, listed under the Diocese of Sacramento. Considering that Nevada had been a state since 1864, I was curious about why it appeared under California. After some further research, I discovered that Nevada was the last of the then 48 states to have its own Catholic diocese, with the Diocese of Reno only being established in 1931. Until then, Nevada fell under the religious jurisdiction of dioceses based in California and Utah.

<img src="{{ site.baseurl }}/assets/images/DIrectory_page48.png" width="80%" alt="Page 48 of the 1921 directory">

Figure 1. St. Mary's Academy in Reno, Nevada, listed under the Diocese of Sacramento (p. 48).

Since my project focuses on California as a state rather than as a religious territory, I excluded the Nevada entries from my dataset.

Although the directory is over a century old, its digitization allows us to work with it in ways its original publishers could not have anticipated. Since the source is in the public domain, I was able to reproduce its pages and publish my own dataset alongside the interactive maps. In doing so, I am making existing historical information available in a different and more accessible format.

## Data Modeling and Extraction

Before working with ChatGPT, I had to decide which information I wanted to extract from the directory. Although my initial instinct was to include as much information as possible, I soon realized that a more detailed dataset was not necessarily a more useful one. My data model went through several revisions before I settled on eight columns:

Name | Type | Street Address | City | Students | Gender | Page | Geocoding Address

I chose to retain two separate address columns to preserve the original historical information while preparing addresses for geocoding. Including the page number also allowed me to trace individual records back to the original source.

In Modeling Space in Historical Texts, Gregory et al. distinguish between spatial data, which tells us where something is located, and attribute data, which tells us more about what is located there (p. 134). This distinction influenced how I approached my dataset. I was not only interested in locating Catholic schools but also in understanding how their characteristics varied geographically. Including information about enrollment, gender, and institution type allowed me to explore these differences.

Rather than uploading the entire directory to ChatGPT, I worked with screenshots from pages 26–28, 29–32, 33–36, 38–41, 42–45, and 48–49. I extracted the information in smaller batches, reviewing the results and refining my parsing prompt as I became more familiar with the structure of the directory. This process eventually produced a dataset of 235 records.

### Parsing Prompt

One of the challenges of designing my parsing prompt was deciding how ChatGPT should interpret the structure of the directory. For example, some institutions offered both elementary and secondary education under the same name. I wanted these to appear as separate records so that I could distinguish between different levels of education in my spatial analysis.

After several adjustments, I developed the following parsing instructions:

> Extract information from the attached screenshots of the 1921 Directory of Catholic Colleges and Schools.
>
> Organize the data into the following columns:
> Name, Type, Street Address, City, Students, Gender, Page, Geocoding Address.
>
> Follow these instructions:
>
> 1. Only include institutions located in California.
> 2. Preserve the original institution names and addresses.
> 3. Record educational divisions separately when they have individual enrollment figures.
> 4. Distinguish student enrollment from staff numbers.
> 5. Leave missing information blank.
> 6. Standardize addresses for geocoding.
> 7. Include the original page number.
> 8. Return the dataset in CSV format.

This process made me realize how much the resulting dataset depended on the instructions I provided. Stewart and Sinha (2025) discuss how the irregular formatting and inconsistent terminology of historical sources complicate automated information extraction. I encountered a similar challenge when working with the directory. While ChatGPT was responsible for extracting the information, I was responsible for deciding how that information would be represented.

## Data Cleaning

Once I received the CSV file from ChatGPT, I opened the spreadsheet and manually compared a selection of entries with the original directory. I checked whether the information appeared in the correct columns and whether any important details had been overlooked during extraction. For example, some institutions shared the same name and address but offered different levels of education. When reviewing repeated entries, I had to check whether they were duplicates or whether they actually represented different educational divisions.

Since I had extracted the information a few pages at a time, I also needed to make sure that everything was consistent across the spreadsheet. This involved checking the formatting of addresses, the spelling of institution names, and the categorization of schools. I also removed several columns that I no longer needed for my analysis in RStudio.

Although the cleaning process required some additional work, it was still considerably faster than extracting and organizing the information manually. However, the quality of the final dataset depended on both ChatGPT's ability to interpret the directory and my own ability to recognize and correct inconsistencies.

## Geocoding

Once I had finished organizing my dataset, I imported the CSV file into RStudio using the geocoding notebook provided in class. I used Nominatim, an open-source geocoding tool that relies on OpenStreetMap data, to convert the addresses into geographical coordinates. This added two new columns to my dataset: latitude and longitude.

My first attempt at geocoding was not as successful as I had hoped. Out of my initial 216 records, only 161 returned coordinates. I went back to the spreadsheet, reviewed the addresses that had failed to geocode, and adjusted their formatting before trying again. I also returned to the directory and extracted additional entries from pages 48 and 49. After several attempts, I was able to geocode 177 out of my final 235 records.

One of the challenges of this process was that I was essentially asking a modern geocoding tool to locate institutions that existed over a century ago. Street names may have changed, schools may have relocated, and some institutions may no longer exist. Even when Nominatim returned coordinates, I could not necessarily assume that they represented the exact location of the institution in 1921.

I decided to keep the remaining 58 records in my dataset despite being unable to map them. The fact that a modern geocoding tool could not locate an institution does not mean that it did not exist. Removing these records would have made my dataset more convenient to work with, but less representative of the original directory.

[Download the complete dataset (CSV)]({{ site.baseurl }}/assets/Maps/catholic_schools_cleaned.csv)

## Interactive Map

<iframe
  src="{{ site.baseurl }}/assets/Maps/catholic_schools_1921.html"
  width="100%"
  height="650"
  title="Catholic Education in California, 1921">
</iframe>

*Figure 1. Geographic distribution of Catholic educational institutions in California in 1921, categorized by institution type and student enrollment.*


## Gender and the Geography of Catholic Education

<<iframe
  src="{{ site.baseurl }}/assets/Maps/gender_comparison_fixed.html"
  width="100%"
  height="650"
  title="Female and Male Catholic Education in California, 1921">
</iframe>

*Figure 2. Synchronized interactive maps comparing the geographic distribution of female and male Catholic educational institutions in California in 1921.*

## Spatial Analysis

The first map reveals two major concentrations of Catholic education in California: the San Francisco Bay Area and Los Angeles. What I found interesting was the contrast between these densely populated clusters and the relatively isolated institutions in smaller towns. An institution in a smaller town may have played a very different role in its community than one located in a city with several educational alternatives.

When comparing the gender maps, I noticed that the differences were not only numerical but also spatial. Female education appeared to have a stronger presence along the southern coast of California. This made me wonder whether the geographical distribution of schools could tell us something about the historical development of women's education. I would be particularly interested in isolating secondary and higher education to see whether this pattern persists across different educational levels.

I also began to think about what other spatial data could be incorporated into my maps. By georeferencing historical maps of California, I could examine how these institutions were positioned in relation to the cities as they existed in 1921. Rather than simply knowing where a school was located, I could explore what surrounded it, how it was connected to other parts of the city, and how its neighborhood developed over time.

Expanding the project to the entire directory would allow me to investigate whether the patterns observed in California were part of a larger national trend. For example, I could examine which regions had a stronger presence of female education and whether the distribution of higher education differed across states. Comparing directories from different decades could also reveal whether geographical inequalities in education increased or decreased over time.

These are questions that I had not considered when initially reading the directory. Mapping the data gave me a way to identify geographical relationships and develop new historical research questions from a source that was originally intended for reference purposes.

## Limitations

Although using ChatGPT made the extraction process considerably faster, one of the main disadvantages of this method is that I was not engaging with every entry in the same way I would have if I had extracted the information manually. When ChatGPT presented the information in a neatly organized spreadsheet, it was easy to focus on the structure of the output rather than question the accuracy of its contents. While I manually reviewed a selection of entries, I cannot guarantee that every record was extracted correctly. If this project were conducted on a much larger scale, finding a balance between automation and human verification would become increasingly important.

Another limitation concerns the decisions I made when modeling the data. Throughout the assignment, I was constantly deciding which information was worth keeping and which information was less relevant to my research. For example, I chose to focus on student enrollment rather than the number of teaching staff or the religious congregations responsible for each institution. Although these decisions made sense for my project, they also determined the kinds of questions that could subsequently be answered using my dataset. Someone interested in the relationship between religious orders and education would have to return to the original directory and extract additional information.

My decision to separate educational divisions also affects how the maps should be interpreted. An institution offering both elementary and secondary education could appear as two records at the same geographical location. Therefore, the number displayed within a cluster does not necessarily represent the number of independent institutions in that area. This is particularly important when comparing cities, as a larger cluster could reflect a greater variety of educational divisions rather than a greater number of schools.

The gender comparison also raises questions about how categories influence our understanding of historical information. By separating female and male education into two maps, I excluded mixed institutions, which accounted for a considerable portion of my original dataset. Although this made the comparison visually clearer, it also meant that an important part of the educational landscape was not represented. Furthermore, having more institutions dedicated to female education does not necessarily indicate that girls had greater educational opportunities. Enrollment, educational level, population size, and geographical accessibility would all need to be considered.

Finally, I think there is an important distinction between digitizing historical information and preserving its historical context. In transforming the directory into a spreadsheet and subsequently into a map, I made the information easier to search, compare, and visualize. However, I also separated individual entries from the way they were originally organized and presented. The digital dataset is therefore not a replacement for the directory but another way of engaging with it.

## Conclusion

I doubt that the people compiling a directory of Catholic schools in 1921 imagined that someone in Abu Dhabi would be using artificial intelligence to extract and map its contents over a century later. Yet, the information they recorded continues to offer possibilities for research that extend far beyond the directory's original purpose.

If I were to undertake a similar project, I would be interested in working with historical business directories of Abu Dhabi and exploring how the city's commercial landscape has changed over time.

Although I did not expect to spend this much time thinking about Catholic education in California, I now find myself wondering what other historical documents could be turned into spatial datasets. I suppose the biggest takeaway from this assignment is that I can no longer look at a list of addresses without wondering what it would look like on a map.


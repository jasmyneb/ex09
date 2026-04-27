---
# Do not edit the text between these lines!
layout: default
---

# ex09: Data Analysis for Continuous Improvement 

## Analysis
Our idea for our analysis was to identify the most common major and class of the students in COMP110 to determine whether the class should be geared more toward noncomp-sci upperclassmen, or comp-sci freshmen. We also wanted to identify how student felt about COMP110's usefulness for post-grad careers. 
We used teh following functions: 
1. `read_csv_rows` - to gather and read our data
2. `select` + `head` - to select the columns that we wanted for our analysis. 
3. `columnar` - to sort our data by counting columns and rows, and giving column names 
4. `counts` + `highest_count` - to count how many times each response was given for our specific columns and then find the most common of each count. 

## Graphical Analysis

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

## Conclusion

Through our analysis, we found that the data does support our recommendation. With the `count` and `highest_count` functions and our graphs we found that there are fewer comp-sci majors than not, with the most common major being neuroscience, and that there are more upperclassmen than freshmen even though COMP110 is an introductory course. Furthermore, "5" was the most common response for both tech_impact and valuable, which moderate/leaning high. Those scores could be increased if we activities were adjusted to increase interest in the student body, making them more relevant. To explore further, it'd be a good idea to look into certain career fields that students are going into, so that the class can not only be geared a bit more toward them, but also encourage students to see the calss as more "impactful" and "valuable". 

A potential cost to changing this feature would be for freshmen, especially those who are planning on majoring in computer science, but don't have much prior coding experience. They might be looking for guidance in their major with this class, but could find it more difficult if most content is not targeted toward their specific needs. 
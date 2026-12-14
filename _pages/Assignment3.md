---
permalink: /Assignment-3/
title: "Assignment-3"
---

		       Assignment 3: Visual AI & Culture 
	       Group work: Deema Al Zoubi & Jane Muendo

## Introduction to our corpus

Our image corpus exploration revealed several limitations in how AI models interpret food images, particularly when asked to identify cultural and geographical origins. We began with a trial of 25 images, representing five images from each continent. One result that stood out was that the model correctly identified zero out of five images from both Africa and Asia. Although this was too small a sample to draw definitive conclusions, it made us question whether broad geographical categories were suitable for the experiment. We therefore expanded our original classification system into ten more specific geographical regions for the final corpus.

<figure>
  <img
    src="{{ '/assets/images/image-1.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 1</figcaption>
</figure>
Image 1: confusion matrix of the trial 25 images 

For Version 2, we used 150 images, with 15 images assigned to each of the ten regions. We deliberately included both internationally recognizable dishes and more specific foods that we were less familiar with. During the collection process, we manually chose every image of each category using the food name as the search name. We discovered dishes we had never encountered before and noticed that some foods from geographically distant regions looked remarkably similar. This made us consider how difficult it might be for a model to distinguish cultural origins using an image alone.

## How well did the algorithms predict our categories?

The results from Orange's confusion matrix showed that geographical classification remained challenging, even after we expanded the number of categories. Out of 150 images, only 24 were correctly classified, giving an overall accuracy of 16%. Since each of our ten categories contained 15 images, the results also allowed us to compare performance across equally sized groups.
<figure>
  <img
    src="{{ '/assets/images/image-2.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 2</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-3.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 3</figcaption>
</figure>

Image 2 and 3: confusion matrix of the 150 image corpus (categorized)

Southern Africa had the highest number of correct predictions, with 4 out of 15 images correctly classified (26.7%). Latin America and the Caribbean, Middle East and North Africa, North America, North, Central and Eastern Europe, and West and Central Africa each had 3 correct predictions (20%). South Asia had 2 correct predictions (13.3%). East and Southeast Asia, East Africa, and Mediterranean and Southern Europe each had only 1 correct prediction (6.7%).
Interestingly, this differed from our initial trial, where both Africa and Asia had zero correct predictions out of five. In the final experiment, Southern Africa had the highest accuracy, while East Africa and East and Southeast Asia remained among the least accurately classified categories. This suggests that the model's performance varied between regions within the same continent, potentially depending on the particular dishes included.
These results suggest that the model struggled to distinguish geographical origins consistently. However, we do not interpret the results as evidence that the model cannot recognize food. Rather, they suggest that recognizing the visual characteristics of a dish is different from identifying its cultural or geographical background.

## What can we learn from the misclassifications?

Some of the most interesting results appeared outside the confusion matrix, where images were assigned to the wrong geographical categories. For example, five images from Latin America and the Caribbean were predicted as North American. Four East African images were classified as East and Southeast Asian, while another three were classified as South Asian. Similarly, four Southern African images were predicted as West and Central African.
The confusion between East Africa and Asian regions was most interesting to us. Most of the East African images that were incorrectly classified were assigned to either East and Southeast Asia or South Asia. We considered whether this could be related to shared ingredients, such as rice, vegetables and meat, as well as similar food presentations. East African pilau or bariis and South Asian biryani use the same basmati rice, caramelized onions, and warm spice color palette. It is possible that most some distinctions between these cuisines depend on preparation methods, cultural traditions and taste as well spices and sauces that are different  rather than visual characteristics that can easily be identified in a photograph.
Our exploration of the uncategorized images in Version 1 also raised questions. We placed all 150 images in one folder and explored their visual groupings through Orange's image visualization and clustering tools. However, we could not identify a clear or consistent pattern explaining why certain images were grouped together. The groupings did not appear to follow an obvious pattern based on colour or shape, and we were unable to determine which visual characteristics the algorithm was prioritizing. Although the visualization showed how the algorithm organized the images, interpreting the reasoning behind those groupings remained difficult.
<figure>
  <img
    src="{{ '/assets/images/image-4.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 4</figcaption>
</figure>

Image 4: image grid of version 1 image corpus (uncategorized) 

We also found it surprising that the model struggled with certain recognizable food characteristics. For example, we expected images of dumplings to be grouped together because of their similar appearance, but they did not cluster as we anticipated. We also expected features such as chopsticks to provide a recognizable visual clue to East Asian food. Similarly, the DVE Captions model appeared more capable of identifying fried fish than fish stew, sometimes describing the latter as meat. These examples suggested that the model could recognize some general visual features without necessarily identifying the specific dish or its cultural background.
We observed different results when exploring the corpus through 2D CLIP and DV Explorer. In 2D CLIP, images appeared to be grouped according to their shapes and visual structures. For example, rolled or cylindrical foods, such as tacos, appeared to be associated together, while round foods such as pies appeared to be associated with pizza. A rolled Ethiopian injera and a hot dog share the same cylindrical geometry on a white plate, while South African Bunny Chow shares the blocky, layered profile of a slice of cake. Without cultural context, the neural network treats geometric similarity as identical in meaning. This suggested that visual resemblance, particularly shape, played a noticeable role in the groupings, even when the foods had different ingredients or cultural origins.
<figure>
  <img
    src="{{ '/assets/images/image-5.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 5</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-6.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 6</figcaption>
</figure>

Image 5 and 6 : image classification from 2d clip of version 1

DV Explorer produced a different set of challenges. Its generated captions frequently mentioned cutlery, especially spoons and forks even if they were not present, rather than identifying the actual dishes. Weirdly, chopsticks were never mentioned even with them being present on the dish. We also noticed that foods with green elements were often described as broccoli, even when they were not broccoli. The captions sometimes focused on generic details of food photography instead of specific ingredients or cultural characteristics. Anything yellow and white was usually recognized as eggs, while food that is rolled or looks cylindrical, was usually mistaken for hotdogs. Bananas were interestingly recognized, but not the food around it. This made us question whether the model was recognizing the actual food or relying on familiar visual patterns commonly associated with food photographs. The captions generated by DV Explorer (such as calling leafy greens "broccoli," calling fufu and stew "a piece of cake," or hallucinating "a fork and a knife") could be a reflection of dataset bias in vision-language models.
<figure>
  <img
    src="{{ '/assets/images/image-7.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 7</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-8.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 8</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-9.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 9</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-10.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 10</figcaption>
</figure>
<figure>
  <img
    src="{{ '/assets/images/image-11.png' | relative_url }}"
    alt="image 1"
    style="max-width: 100%; height: auto;">

  <figcaption>image 11</figcaption>
</figure>
Images 7-11: image captions generated from dv explorer of version 1 

## What would we teach our own algorithm?

If we could train our own algorithm, our main goal would be to teach it to recognize food in relation to its cultural origins rather than relying exclusively on visual appearance. At a basic level, we would want it to identify colours, textures, shapes, ingredients and broad food types. These features could help it organize images more consistently and produce more interpretable groupings.
However, if we could develop a more advanced model, we would want it to distinguish between cultural food traditions. This would require more than visual information. We would want the model to consider ingredients, preparation methods, traditional names, geographical origins and cultural context. For example, recognizing dumplings should involve more than identifying their general shape. The model should ideally understand that similar-looking dishes can belong to different culinary traditions.This connects to Arnold and Tilton's discussion in Distant Viewing, especially their emphasis on annotation and labeling. Before images can be computationally analyzed, they must be translated into structured labels that reflect the questions researchers want to investigate. However, these labels cannot capture every meaning contained in an image. This was relevant to our project because our decision to label images by geographical region shaped what the model was being asked to predict. A food photograph contains many possible features, but our classification system prioritized geographical identity. Because "West & Central Africa" or "Mediterranean & Southern Europe" are geopolitical and cultural categories rather than uniform visual categories, a single region contains wildly different-looking foods (e.g., soups, flatbreads, grilled meats, and pastries), forcing the algorithm to guess across overlapping visual features. The model's difficulty with this task made us recognize that labels are not neutral or self-evident: they represent human decisions about how images should be interpreted.

This project changed how we thought about the relationship between AI and visual culture. We initially expected that models might identify geographical food traditions through recognizable visual patterns. Instead, our results showed that recognizing a food's appearance is not the same as understanding its cultural background. We also learned that the process of collecting, organizing and labeling images is itself an interpretive process. The models did not simply reveal what was already present in our corpus; their outputs depended on the features they were designed to recognize and the categories we established. Finally, we could say that AI can be useful for exploring large collections of images and identifying visual patterns, but interpreting those patterns still requires human knowledge, cultural context and critical judgment. 




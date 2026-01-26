# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
Bad Data Visualization Example: http://averagemaps.blogspot.com/2013/10/isoline-map.html
      Why this visualization is classified as bad:
      - This visualization attempts to communicate global temperature variation using an isoline map. While visually striking, it exhibits several weaknesses that limit its effectiveness as a communication tool.
      - First, the visualization lacks essential contextual information. The data source, time period, and measurement methodology are not clearly indicated. According to course material, effective visualization must allow viewers to assess credibility and interpret results within context; without provenance, the visualization cannot be critically evaluated.
      - Second, the classification of temperature intervals is problematic. The discrete bands represent differences of up to 700 hours between categories, yet these transitions are shown as abrupt color steps. This violates principles of perceptual accuracy, as viewers may infer sharp boundaries where the underlying data are continuous. A continuous variable such as temperature is more appropriately represented using smooth gradients.
      - Third, the absence of geographic reference cues reduces interpretability. Without latitude and longitude lines, country boundaries, or terrain indicators, users struggle to relate the visual patterns to real-world locations. This limits the visualization’s usefulness for analytical or educational purposes.
      - Finally, while the color scheme transitions intuitively from cool blues to warm reds, it does not account for accessibility concerns such as color-vision deficiency, nor does it include a clearly labeled legend indicating exact numeric values.


Good Data Visualization Example: https://public.tableau.com/app/profile/athnfrnclr/viz/MakeoverMondayWeek1_17681354515790/TallestRollerCoastersintheWorld
    Why this visualization is classified as good:
    - This Tableau visualization effectively communicates information about the tallest roller coasters in the world through thoughtful design aligned with purpose, audience, and medium.
    - First, the visual design strongly reinforces the narrative theme. The vertical layout mirrors the concept of height, while the color palette and graphic elements (such as clouds and structural lines) support intuitive interpretation. This alignment between form and message enhances comprehension and engagement.
    - Second, the visualization demonstrates effective information hierarchy. Primary data (roller coaster heights) are immediately visible, while secondary information is available through interactive tooltips and expandable elements. This supports both casual viewers and users seeking deeper exploration.
    - Third, the visualization makes excellent use of the interactive medium. Hover interactions, embedded guides, and clickable information panels allow users to explore the dataset without overwhelming the initial display, consistent with best practices for digital visualization.
    - Finally, the chart employs clear labeling and consistent encoding, reducing cognitive load and enabling quick comparison between categories.

      ```
    - How could this data visualization have been improved?  
      ```
    How this bad visualization could be improved:
      - Provide contextual metadata, including data source, year(s) represented, units, and uncertainty, to support informed interpretation.
      - Replace discrete classification with a continuous color scale, ensuring that the visual encoding matches the continuous nature of temperature data.
      - Add geographic reference features, such as latitude–longitude gridlines, country labels, or subtle terrain shading, to anchor interpretation spatially.
      - Improve accessibility, for example by using a perceptually uniform color map and including numeric labels or interactive tooltips where possible.

    How this good visualization could be improved:
    - Improve cross-medium accessibility. The visualization relies heavily on interactivity; if exported to static or print formats, much contextual information would be lost. Providing a simplified static version or annotations would improve portability.
    - Refine visual emphasis. Certain decorative structural elements draw attention away from the main data. Reducing visual prominence in nonessential regions would strengthen focus on the core message.
    - Enhance text legibility. Some fonts are relatively small and thin, which may reduce readability for users with visual impairments or on smaller screens.
      
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 10/26/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

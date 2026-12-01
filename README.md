# priority-atx-food-safety-app
My app helps Austin restaurant goers decide which restaurant they would like to visit by evaluating existing restaurant inspection grades and classifying them into top performing, most inspected, and cuisine.
> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Austin restaurant goers do not always realize the cleanliness and reality of the places they go to eat. My app helps them make a more informed decision and allows customers to feel confident in the quality and cleanliness of the restaurants they frequent.

## What it does
My app answers three questions:
1. **Zip Code:** How are the scores distributed and which zip codes score the highest and are most frequently inspected?
2. **Top Scores:** Which restaurants received the minimum score (input by the user)?
3. **Cuisine:** What type of food and establishment are the restaurants in "Allowed"?

## Data
The [Food Establishment Inspection Scores]([https://www.kaggle.com/datasets/artermiloff/steam-games-dataset](https://data.austintexas.gov/stories/s/Food-Establishment-Inspection-Scores/7scf-8i7v)) is found on data.austintexas.gov, or the official data portal for the city of Austin. This dataset provides information about Food Inspection Scores reported by APH Environmental Health Officers.  Facilities in Austin receive 1-3 routine inspections per year depending on their overall risk score. The dataset is used for this project filters . This repo uses `[food_establishment_inspection_scores.csv]`.

## Built with
- Python and pandas, in Google Colab
- Gemini LLM API

## How to run it
Download food_establishment_inpsection_scoes.csv from Kaggle (2023-2026 data) and upload to your Google Drive. Make sure it is located with in 3 folders deep. Open the notebook in Colab and add the "PREMIUM_KEY" API secret and give it notebook access. The data is filtered to only include inspections from 2026, the most recent data, so the amount is feasible and doable using the API key.

## Example output
Listed below is an example output of places that have scored above a 96, are located in the allowed zip codes, and have been classified by cuisine.

Drury Inn|78752|100.0 | None
Calderon Curations|78758|99.0 | None
TCBY|78701|97.0 | Dessert
Taco Bell #30150|78753|100.0 | Mexican
Banquets Marriott Hotel Austin Downtown|78701|99.0 | None
Shop 24|78701|96.0 | None
OOB - Tortilleria Krystal|78753|96.0 | Mexican
PF - Tokyo Gardens Catering, LLC|78660|98.0 | Asian
River Oak Elementary|78758|98.0 | None
PF - Starbucks Coffee #14446|78660|97.0 | Coffee/Cafe
Fairmont Austin - Banquet Operation (Level 3,4,5)|78701|100.0 | None
PF - Brookhollow Elementary School|78660|99.0 | None
Wholly Cow Burgers - Manchaca|78652|97.0 | Burgers
Ashford Montessori|78660|100.0 | None
Scruffy's Convenient Store|78701|98.0 | None
PF - Pint Sized Ice Cream LLC|78660|99.0 | Dessert
Chick-fil-A|78701|96.0 | American
Levy at Q2 Stadium/East Club|78758|100.0 | American
PF - Dippin Dots Wave Pool|78660|98.0 | Dessert
PF - Jessica Carpenter Elementary School|78660|100.0 | None

## AI Use Disclosure
* **I used AI tools while completing this work:** Yes
* If yes:
  * **Tools used (include all):** Claude
  * **What I asked AI for (1-2 lines):** I asked Claude to help filter the dataset down to only 2026, which required converting the dates and changing formatting a bit. I also had it help me in sub question 3 to correctly classify the cuisine because it originally kept getting everything wrong. Lastly, I used it to help me combine the final output so both the restaurant type as well as the zip code and score would be displayed.
  * **What I added, changed, or fixed in the AI's output (1-2 lines):** I added to_datetime and .dt.year to help filter the data. I also added the list if gudielines and rules and the list of keyword hints written by Claude so I got an AI's perspective on how to correctly identofy and inserted those so Gemini could follow. Lastly, it recommended looping through allowed and stringing together options.details and allowed.
  * **What I designed and wrote entirely myself (1-2 lines):** I wrote all code by myself.
* **I understand every line of code I am submitting:** Yes

## Author
[Riley Dunn](https://www.linkedin.com/in/riley-dunn-8a850b352/)

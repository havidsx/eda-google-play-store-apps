# Exploratory Data Analysis - **Google Play Store Apps**

Exploratory Data Analysis of the Google Play Store Apps dataset containing more than 10,000 applications to understand trends in the Android app market.

Dataset : https://www.kaggle.com/datasets/lava18/google-play-store-apps

Features information :

* **App** : Application name.
* **Category** : Category the app belongs to.
* **Rating** : Overall user rating of the app.
* **Reviews** : Number of user reviews for the app.
* **Size** : Size of the app.
* **Installs** : Number of user installs for the app.
* **Type** : Whether the app is paid or free.
* **Price** : Price of the app.
* **Content Rating** : Age group the app is targeted at.
* **Genres** : In addition to the main category.
* **Last Updated** : Date when the app was last updated.
* **Current Ver** : Current version of the app available.
* **Android Ver** : Minimum required Android version.


## **Summary**

* The 'Game', 'Communication', and 'Tools' categories account for the largest numbers of installations, demonstrating that category popularity is driven more by user demand than by the number of available applications. Categories containing more applications, such as 'Family', do not necessarily achieve the highest installation counts.

* 'Free' applications dominate the dataset, accounting for 92.2% of all applications and contributing virtually all installations across the top ten most-installed categories. Differences in median ratings between 'Free' and 'Paid' applications are generally small, although comparisons involving paid apps should be interpreted cautiously because of their limited sample sizes.

* User engagement, represented by review activity, plays an important role in rating completeness. Categories with higher median review counts tend to exhibit lower proportions of missing ratings, supported by a strong negative Spearman's rank correlation (ρ = -0.753). This suggests that applications receiving limited user feedback are more likely to have missing rating values.

* While applications with larger numbers of reviews tend to exhibit more stable ratings, the overall relationship between review count and rating value remains relatively weak. In contrast, installation counts show a very strong positive monotonic relationship with review counts (ρ = 0.968), indicating that more widely installed applications generally receive substantially more user reviews.

* Overall, the analysis suggests that user engagement, reflected through installations and reviews, is more strongly associated with rating availability than with rating magnitude, while the dominance of free applications shapes many of the observed patterns within the dataset.

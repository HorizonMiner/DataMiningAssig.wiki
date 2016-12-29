## A. Description of Dataset

1. This dataset is leeched from 5000+ movies on IMDB to obtain the insight of how great a movie without relying on human critics and human instinct or whether its based on the number of faces in movie poster.
2. This dataset has 28 variables, which are color, director_name, num_critic_for_reviews, duration, director_facebook_likes, ctor_3_facebook_likes, actor_2_name, actor_1_facebook_likes, gross, genres, actor_1_name, movie_title, num_voted_users, cast_total_facebook_likes, actor_3_name, facenumber_in_poster, plot_keywords, movie_imdb_link, num_user_for_reviews, language, country, content_rating, budget, title_year, actor_2_facebook_likes, imdb_score, aspect_ratio and movie_facebook_likes.
3. There are some observations of some variables which are empty and not filled.
4. Some fields has strange html tag in it.
5. There are some observations of some variables with "Not Available" value.
6. The genre and plot_keyword variables has composite values in it.

## B. Possible Insights

1. Predict "greatness" of the movie based on its genre, director, actors and language.
2. Predict IMDB score based on the budget and director.
3. Predict a director's next movie genre.
4. Predict IMDB score based on director, actors and movie likes on facebook.
5. Predict gross income based on IMDB score, budget and number of likes.

## B. Possible Insights
1. Plot of facebook likes agaisnt year:
```r
plot(x = dataset$title_year, y = dataset$movie_facebook_likes, xlab = "Year", ylab = "Facebook Likes", main = "Facebook Likes against Year", type = "l")
```
![Facebook Likes Against Year](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part1/images/FbLikesAgainstYear.png)
This plot shows that older movies clearly have less facebook likes and recent movies have the most facebook likes.

## C. Relevant Data Mining Techniques
1. In order to find movies with similar plot and genre, a clustering algorithm can be used, such as k-nearest neighbours and k-means. Clustering is suitable for finding similar plot, since our data set contains a plot_keywords feature, which provides keywords related to the story of the movie. Similar words are best represented with a clustering algorithm. This can be used in a recommendation system.
2. For predicting whether a given movie is of a certain category or not, a classification algorithm can be used, such as decision tree.
3. Association rule mining technique can be used to determine the kind of movie that a director will most likely make next given the most frequent genre of movie that the director makes.

## D. Data Quality Issues



## E. Data Pre-processing



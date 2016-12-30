# Setup
1. To load dataset:

    ```r
dataset <- read.csv("dataset/movie_metadata.csv")
    ```

# A. Description of Dataset

1. This dataset is scraped from 5000+ movies on IMDB to obtain the insight of how great a movie without relying on human critics and human instinct or whether its based on the number of faces in movie poster.

2. This dataset has 5043 observations and 28 variables.
    ```r
dim(dataset)
    ```

    ```
## [1] 5043   28
    ```

3. This dataset has 28 variables, which are `color`, `director_name`, `num_critic_for_reviews`, `duration`, `director_facebook_likes`, `actor_3_facebook_likes`, `actor_2_name`, `actor_1_facebook_likes`, `gross`, `genres`, `actor_1_name`, `movie_title`, `num_voted_users`, `cast_total_facebook_likes`, `actor_3_name`, `facenumber_in_poster`, `plot_keywords`, `movie_imdb_link`, `num_user_for_reviews`, `language`, `country`, `content_rating`, `budget`, `title_year`, `actor_2_facebook_likes`, `imdb_score`, `aspect_ratio` and `movie_facebook_likes`.

    ```r
names(dataset)
    ```

    ```
##  [1] "color"                     "director_name"            
##  [3] "num_critic_for_reviews"    "duration"                 
##  [5] "director_facebook_likes"   "actor_3_facebook_likes"   
##  [7] "actor_2_name"              "actor_1_facebook_likes"   
##  [9] "gross"                     "genres"                   
## [11] "actor_1_name"              "movie_title"              
## [13] "num_voted_users"           "cast_total_facebook_likes"
## [15] "actor_3_name"              "facenumber_in_poster"     
## [17] "plot_keywords"             "movie_imdb_link"          
## [19] "num_user_for_reviews"      "language"                 
## [21] "country"                   "content_rating"           
## [23] "budget"                    "title_year"               
## [25] "actor_2_facebook_likes"    "imdb_score"               
## [27] "aspect_ratio"              "movie_facebook_likes"
    ```

# B. Possible Insights
1. Plot of facebook likes agaisnt year:

    ```
plot(x = dataset$title_year, y = dataset$movie_facebook_likes, 
xlab = "Year", ylab = "Facebook Likes", main = "Facebook Likes against Year", type = "l")
    ```

    ![Facebook Likes Against Year](https://github.com/HorizonMiner/DataMiningAssig/blob/master/Part1/images/FbLikesAgainstYear.png)

    This plot shows that older movies clearly have less facebook likes and recent movies have the most facebook likes.

2. Mean of standard deviation of IMDB score with respect to director: 

    ```
# Step 1: Create empty data frame with two columns
directorWithSD <- data.frame(director = character(), standard_deviation = numeric())

# Step 2: Calculate standard deviation of IMDB score for each director
for (director in unique(dataset$director_name)) {
  standardDeviation <- sd(dataset$imdb_score[dataset$director_name == director])
  
  # Append to data frame
  directorWithSD <- rbind(directorWithSD, data.frame(director = director, standard_deviation = standardDeviation))
}

# Step 3: Calculate mean of standard deviation column
mean(directorWithSD$standard_deviation, na.rm = TRUE) 
    ```

    ```
## [1] 0.636415
    ```

This shows that directors are consistent since their standard deviation of IMDB score on average is not more than 1.

# C. Relevant Data Mining Techniques
1. In order to find movies with similar plot and genre, a clustering algorithm can be used, such as k-nearest neighbours and k-means. Clustering is suitable for finding similar plot, since our data set contains a plot_keywords feature, which provides keywords related to the story of the movie. Similar words are best represented with a clustering algorithm. This can be used in a recommendation system.

2. For predicting whether a given movie is of a certain category or not, a classification algorithm can be used, such as decision tree.

3. Association rule mining technique can be used to determine the kind of movie that a director will most likely make next given the most frequent genre of movie that the director makes.

# D. Data Quality Issues

1. There are NAs in the dataset.
    * Number of NAs:

    ```r
sum(is.na(dataset))
    ```

    ```
## [1] 2059
    ```

2. There are empty values in observations.
   * Number of empty cells:

    ```r
# Check whether the cell is empty
isCellEmpty = function(cell)
{
    as.character(cell) == ""
}

# Calculate number of empty cells with no values
numEmptyCellsInDataFrame = function(dataFrame)
{
    boolVec = as.vector(apply(dataFrame, 2, isCellEmpty))
    unname(summary(boolVec)["TRUE"])
}

numEmptyCellsInDataFrame(dataset)
    ```

    ```
## [1] 639
    ```

3. All movie titles are delimited with a non-ascii character.
    * Movie title for the first ten rows in this dataset:

    ```r
dataset$movie_title[1:10]
    ```

    ```
##  [1] AvatarÂ                                                 
##  [2] Pirates of the Caribbean: At World's EndÂ               
##  [3] SpectreÂ                                                
##  [4] The Dark Knight RisesÂ                                  
##  [5] Star Wars: Episode VII - The Force AwakensÂ             
##  [6] John CarterÂ                                            
##  [7] Spider-Man 3Â                                           
##  [8] TangledÂ                                                
##  [9] Avengers: Age of UltronÂ                                
## [10] Harry Potter and the Half-Blood PrinceÂ
    ```

4. There are composite words in keyword and genre.
    * Genres and plot keywords for the first four rows in this dataset:

    ```r
dataset[1:4, c("genres", "plot_keywords")]
    ```

    ```
##                            genres                                                    plot_keywords
## 1 Action|Adventure|Fantasy|Sci-Fi                           avatar|future|marine|native|paraplegic
## 2        Action|Adventure|Fantasy     goddess|marriage ceremony|marriage proposal|pirate|singapore
## 3       Action|Adventure|Thriller                              bomb|espionage|sequel|spy|terrorist
## 4                 Action|Thriller deception|imprisonment|lawlessness|police officer|terrorist plot 
    ```

5. There are duplicates in the dataset.
    * Number of duplicates:

    ```r
sum(duplicated(dataset))
    ```

    ```
## [1] 45
    ```

6. There are duplicate movie titles. However, it cannot be removed completely since there may be different directors with the same movie title or different number of user votes.

    * Number of duplicate movie titles:

    ```
sum(duplicated(dataset$movie_title))
    ```
    ```
## [1] 126
    ```

    * Number of duplicate movie titles with director:

    ```r
sum(duplicated(dataset[,c("movie_title", "director_name")]))
    ```

    ```
## [1] 124
    ```

    This shows us that there are 2 movies with the same title but with different directors.

    * Number of duplicate movie titles with number of voted users:
    ```
sum(duplicated(dataset[,c("movie_title", "num_voted_users")])) # yields 47
    ```

    ```
## [1] 47
    ```

    This shows us there are 79 movies with the same title but with different number of votes.

7. Column order in dataset is random. 
    * Sixth variable to eighth variable:

    ```
names(dataset)[6:8]
    ```

    ```
## [1] "actor_3_facebook_likes" "actor_2_name" "actor_1_facebook_likes"
    ```

This shows that column order is random.

# E. Data Pre-processing



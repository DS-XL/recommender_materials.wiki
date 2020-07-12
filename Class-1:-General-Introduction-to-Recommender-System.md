
***

# What you should do before the class
1. Please read this blog post:

["Comprehensive Guide to build a Recommendation Engine from scratch"](https://www.analyticsvidhya.com/blog/2018/06/comprehensive-guide-recommendation-engine-python/)

2. Please prepare the answers to the questions in the next session. 
Please use slides to convey your ideas when answering the questions. 
you can find the slides template at the [home page](https://github.com/DS-XL/recommender_materials/wiki/Recommender-Home-Page)

***
# High-level introduction to the recommendation engine
Please read the above blog post before the first class. Explain the below concepts:

* Q1: What is the purpose of the recommendation engine? (5 minutes)
* Q2: What is content-based filtering? (5 minutes)
* Q3: What is collaborative filtering? (5 minutes)
* Q4: Why is popularity important in recommendation engines? (5 minutes)
* Q5: What is matrix factorization? (5 minutes)
* Q6: How to use matrix factorization in recommendation engine? (5 minutes)
* Q7: Why evaluation of recommendation engine is tricky? (5 minutes)
* Q8: What are the typical evaluation metrics? (10 minutes)


***
# Additional discussion points

1. Content-based filtering v.s. collaborative filtering
1. What does normalization mean to collaborative filtering? Is it necessary? Why?
1. Do you think every input in the distance measurement should have the same weight? If not, how would you weight them differently?
1. Please come up with a toy example and hand calculates collaborative filtering results.
1. Please come up with a toy example and hand calculates evaluation metrics. 
1. Code collaborative filtering from scratch. How can you use it for content-based filtering?
1. How exactly is the below calculated? ![image](https://user-images.githubusercontent.com/66924446/85938111-9245a400-b8cf-11ea-9efd-b836181f79d5.png)
1. Interesting. This is actually not a very common way of calculating the result. Can you think about why? ![image](https://user-images.githubusercontent.com/66924446/85938231-fe74d780-b8d0-11ea-9d62-ef9d672f3ee9.png)
1. Cold start problem. ![image](https://user-images.githubusercontent.com/66924446/85938304-a12d5600-b8d1-11ea-8ce9-b6a1317271d9.png)



***
# A few more resources

Using different packages: [Various Implementations of Collaborative Filtering](https://towardsdatascience.com/various-implementations-of-collaborative-filtering-100385c6dfe0)

Code up a recommender with pandas: [How to build a Simple Recommender System in Python](https://towardsdatascience.com/how-to-build-a-simple-recommender-system-in-python-375093c3fb7d)

A good series: 
> * [Recommender Systems with Python — Part I: Content-Based Filtering](https://heartbeat.fritz.ai/recommender-systems-with-python-part-i-content-based-filtering-5df4940bd831)
> * [Recommender Systems with Python— Part II: Collaborative Filtering (K-Nearest Neighbors Algorithm)](https://heartbeat.fritz.ai/recommender-systems-with-python-part-ii-collaborative-filtering-k-nearest-neighbors-algorithm-c8dcd5fd89b2)
> * [Recommender Systems with Python — Part III: Collaborative Filtering (Singular Value Decomposition)](https://heartbeat.fritz.ai/recommender-systems-with-python-part-iii-collaborative-filtering-singular-value-decomposition-5b5dcb3f242b)

How to calculate cosine similarity: [Cosine Similarity between 2 Number Lists](https://stackoverflow.com/questions/18424228/cosine-similarity-between-2-number-lists)

***

# Content-based Recommender Excercise
Pay attention to the resources above if you encounter difficulties doing the below tasks.

1. Convert the pictures below into item characters
1. Write Calculation of cosine similarity
1. Use cosine similarity for the recommendation
1. Evaluate your results and improve your algorithm

![image](https://user-images.githubusercontent.com/66924446/86528668-ecb2a780-be6f-11ea-8fd6-2f059a71f011.png)
![image](https://user-images.githubusercontent.com/66924446/86528685-0d7afd00-be70-11ea-8171-533b91230255.png)
![image](https://user-images.githubusercontent.com/66924446/86528698-21befa00-be70-11ea-8d48-ba12a78d86ec.png)
![image](https://user-images.githubusercontent.com/66924446/86528709-37342400-be70-11ea-9f73-2b8c1d27bf09.png)
![image](https://user-images.githubusercontent.com/66924446/86528712-431fe600-be70-11ea-8029-2c439d19a05b.png)

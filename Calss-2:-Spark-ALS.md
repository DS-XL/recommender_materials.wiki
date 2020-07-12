

***
# What you should do before the class
1. Please read the below materials

[Spark ALS sample code](http://www.learnbymarketing.com/644/recsys-pyspark-als/)

[Spark CFMF documentation ](https://spark.apache.org/docs/2.2.0/ml-collaborative-filtering.html)

[Matrix factorization techniques for recommender systems](https://datajobs.com/data-science-repo/Recommender-Systems-[Netflix].pdf)

[Algorithmic Acceleration of Parallel ALS for Collaborative Filtering: Speeding up Distributed Big Data Recommendation in Spark](https://arxiv.org/abs/1508.03110)

[Large-Scale Parallel Collaborative Filtering for the Netflix Prize](https://endymecy.gitbooks.io/spark-ml-source-analysis/content/%E6%8E%A8%E8%8D%90/papers/Large-scale%20Parallel%20Collaborative%20Filtering%20the%20Netflix%20Prize.pdf)

[Collaborative filtering for implicit feedback datasets](http://yifanhu.net/PUB/cf.pdf)

2. Please prepare the answers to the questions in the next session. 
Please use slides to convey your ideas when answering the questions. 
you can find the slides template at the [home page](https://github.com/DS-XL/recommender_materials/wiki/Recommender-Home-Page)

***
# Please present the answer to the below questions
1. How is ALS differ from the SVD/SGD/common CFMF? (10 minutes)
1. What's the difference between implicit and explicit data? How is Spark ALS treating them differently? (10 minutes)
1. What is cold start problem in recommendation engine? How can you deal with it? (10 minutes)
1. what are the major functions of the spark ALS API? (10 minutes)
1. One noteworthy point about spark ALS not included in the above questions. (5 minutes x 4)

![image](https://user-images.githubusercontent.com/66924446/86528501-21bdfa80-be6e-11ea-85cd-9c4802b28273.png)

![image](https://user-images.githubusercontent.com/66924446/86528508-4914c780-be6e-11ea-9943-d2f32474952c.png)

***
# Spark installation
[Install on mac](https://www.freecodecamp.org/news/installing-scala-and-apache-spark-on-mac-os-837ae57d283f/)

[Install on windows](https://www.knowledgehut.com/blog/big-data/how-to-install-apache-spark-on-windows)

[Install on linux](https://www.tutorialspoint.com/apache_spark/apache_spark_installation.htm)

[Install on Azure Notebook](https://github.com/microsoft/recommenders)

# Set up spark in jupyter notebook
[pyspark in jupyter](https://www.sicara.ai/blog/2017-05-02-get-started-pyspark-jupyter-notebook-3-minutes)

[Create conda environment kernel in jupyter notebook](https://github.com/DS-XL/AI_products_common_practices/wiki/Create-conda-environment-kernel-in-jupyter-notebook)

# Install Spark in Docker Container
For people who have difficulties installing spark on windows, please try to see whether this can solve your problem.

[Quick-start Apache Spark Environment Using Docker Containers](http://maxmelnick.com/2016/06/04/spark-docker.html) 

***
# Additional question
1. Why SGD compared to GD?
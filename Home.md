# ICP6

In Class Programming for Clustering using KMeans and Dimension reduction using PCA.

Marcus Wong Ken Ji

2/26/2021

Description of ICP: Learning and implementing Clustering techniques using KMeans, elbow method, Dimension reduction using PCA, and determining if it affects the Silhouette score.

# Question 1 Code.

![image](https://user-images.githubusercontent.com/72952948/109375949-94109e80-7886-11eb-8a5b-625a06e10601.png)

I begin by importing the appropriate modules and reading the CC.csv file. Then, I checked the dataset for null values and output each column and the null value count. I then replaced all null values of those columns with the mean value. Next, I applied the KMeans method and set the number clusters to 3. Lastly, I plotted the graph for the Elbow Method and outputted the Silhouette score.

Elbow Method graph for Q1.

![image](https://user-images.githubusercontent.com/72952948/109376077-97585a00-7887-11eb-9223-83a5db3be2df.png)

Null value data and the Silhouette score for Q1.

![image](https://user-images.githubusercontent.com/72952948/109376100-c40c7180-7887-11eb-99ad-f30c98ff8208.png)

# Question 2 Code.

![image](https://user-images.githubusercontent.com/72952948/109376125-fd44e180-7887-11eb-80a6-bddb8c3f8664.png)
![image](https://user-images.githubusercontent.com/72952948/109376139-18175600-7888-11eb-9057-f295ec137a34.png)

For Question 2, I began by importing the appropriate modules and reading the CC.csv file. I repeated most of the steps in question 1 but applied a scaling method in order to obtain a new Silhouette score that is lower than in Q1, due to the fact that the clusters are now closer to each other compared to Question 1.

Elbow Method graph for Q2

![image](https://user-images.githubusercontent.com/72952948/109376239-cfac6800-7888-11eb-81d5-0357fc88fc62.png)

Silhouette score for Q2

![image](https://user-images.githubusercontent.com/72952948/109376267-f9fe2580-7888-11eb-9406-8b18593ce695.png)

# Question 3 Code.

![image](https://user-images.githubusercontent.com/72952948/109376321-4ba6b000-7889-11eb-9093-3a6a688e53cf.png)
![image](https://user-images.githubusercontent.com/72952948/109376333-611bda00-7889-11eb-959d-ee160582a4c2.png)

For Question 3, I repeated most of the steps from questions 1 and 2, but instead of using just KMeans, I applied PCA to decrease the number of columns and then used the KMeans algorithm on the PCA Result. I then calculated the new Silhouette score for Question 3 and it higher than the Silhouette score in Question 2. 

Elbow Method graph for Q3

![image](https://user-images.githubusercontent.com/72952948/109376476-45650380-788a-11eb-81e1-b9d30730a9ad.png)

Cluster graph for Q3

![image](https://user-images.githubusercontent.com/72952948/109376484-5b72c400-788a-11eb-93e5-cbee6039f8b8.png)

Silhouette Score for Q3

![image](https://user-images.githubusercontent.com/72952948/109376498-77766580-788a-11eb-9616-13ed457c611b.png)


Video Link :https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=7f29b9df-8d1d-46d0-b434-acdc005ba063

# Conclusion

This week I was able to learn about clustering and also different methods to manipulate the Silhouette score of a certain dataset that functions as the accuracy. By completing the three questions I was able to deduce that using the KMeans algorithm alone is not as good as using the KMeans algorithm along with the PCA.


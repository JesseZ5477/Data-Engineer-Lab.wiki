### Difference between dynamic frame and Spark frame:
 1. A DynamicFrame is similar to a DataFrame, except that each record is self-describing, so no schema is required initially. Instead, AWS Glue computes a schema on-the-fly.
 2. You want to use DynamicFrame when,Data that does not conform to a fixed schema. toDF()
 3. When switching to DF, you can use pyspark utility.


![image](https://user-images.githubusercontent.com/124141000/218383628-7080bf25-4880-41d4-b129-33dd3d761a78.png)


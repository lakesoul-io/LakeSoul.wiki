# 1、准备环境，替换cassandra_host为实际IP地址(若spark-shell启动已带参数，忽略SparkSession.builder步骤)
    import org.apache.spark.sql._
    import spark.implicits._
    import com.dmetasoul.lakesoul.tables.LakeSoulTable
    val spark = SparkSession.builder.master("local")
      .config("spark.dmetasoul.lakesoul.meta.host", "cassandra_host")
      .config("spark.sql.extensions", "com.dmetasoul.lakesoul.sql.LakeSoulSparkSessionExtension")
      .getOrCreate()
# 2、使用环境进行相关操作

   ## 1) 创建表
        val df = Seq(("2021-01-01",1,"rice"),("2021-01-01",2,"bread")).toDF("date","id","name")
        val tablePath = "/home/jovyan/test"
        df.write
          .mode("append")
          .format("lakesoul")
          .option("rangePartitions","date")
          .option("hashPartitions","id")
          .option("hashBucketNum","2")
          .save(tablePath)

   ##  2) 查询相关表内容
        val df1 = spark.read.format("lakesoul").load(tablePath)
        //or
        val df2 = LakeSoulTable.forPath(tablePath).toDF
        df2.show()

   ## 3) 使用upsert更新 
        val lakeSoulTable = LakeSoulTable.forPath(tablePath)
        val extraDF = Seq(("2021-01-01",3,"chicken")).toDF("date","id","name")
        lakeSoulTable.upsert(extraDF)

   ##  4) 使用update更新
        lakeSoulTable.update(col("date") > "2021-01-01", Map("date" -> lit("2021-01-02")))

   ## 5) 带条件删除表内容或者直接删除整表
        lakeSoulTable.delete("date='2021-01-01'")
        lakeSoulTable.delete()

   ## 6) 使用compaction 对增量文件进行带条件合并
        //compaction on the specified partition
        lakeSoulTable.compaction("date='2021-01-01'")
        //compAction on all partitions of the table
        lakeSoulTable.compaction()
        //compaction on all partitions, but only partitions meet the conditions will be performed
        lakeSoulTable.compaction(false)
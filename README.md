### Step 1: Docker Installation
- Got to here: https://docs.docker.com/desktop/setup/install/mac-install/ and try to follow the instructions to install docker if you don't have it.
- The Open docker Desktop on your machine

### Step 2: Hadoop setup 
- Go anywhere in machine.  `cd ~/Documents` and create a directory for your project. maybe call it "BigData". `mkdir BigData`.
- Open that directory with any of your coding editor. `vscode` or `intelJ` etc.
- Inside your editor, create these files. 
  - `docker-compose.yml` https://github.com/rukundoeric/BigData2/blob/main/docker-compose.yml
  - `hadoop.env` hadoop.env)[https://github.com/rukundoeric/BigData2/blob/main/hadoop.env
- After that execute `docker-compose down && docker-compose up -d` to start all the containers
- After that, you should see that all containers are running from your Docker Desktop. It should look similar to the image below.
  <img width="1180" height="471" alt="Screenshot 2026-04-23 at 20 03 51" src="https://github.com/user-attachments/assets/893ccdd2-810f-4124-9983-8c251d803969" />
- After this, you should be able to access Hadoop in your browser under the following URLs:
   -  Hadoop Web UIs:
       1. NameNode (HDFS): http://localhost:9870
          - Browse HDFS files, check cluster health, view DataNodes
       2. ResourceManager (YARN): http://localhost:8088
          - Monitor running applications, view cluster resources
       3. History Server: http://localhost:8188
          - View completed job history and logs
         
### Step 3: Upload files to Hadoop HDFS
- Under the same project, create another directory called data. `mkdir data`. Inside that directory, create another directory called data, too and the create some files inside. make sure these files have some content so that we will have something to analyze. 
  ```
  mkfile 5k input.txt
  mkfile 300m sentimatedata.txt
  mkfile 45m output_results.txt
  ```
- The file structure should look like this:
   <img width="401" height="287" alt="Screenshot 2026-04-23 at 20 28 33" src="https://github.com/user-attachments/assets/11b72ee1-c877-42ea-b6c1-c25377bc59e1" />
- After that, run this command again to restart Docker: `docker-compose down && docker-compose up -d`
- Create `/emma` directory in HDFS: `docker exec namenode hdfs dfs -mkdir -p /emma`
- Upload all files to HDFS: `docker exec namenode sh -c "hdfs dfs -put /data/data/* /emma/"`
- Verify upload: `docker exec namenode hdfs dfs -ls /emma`. you should see something simular to the following screeenshot
   <img width="977" height="281" alt="Screenshot 2026-04-23 at 20 35 14" src="https://github.com/user-attachments/assets/e974cb2c-2162-4bf7-87d2-8207cd022165" />
- You can also verify this in your browser by navigating to:   http://localhost:9870 -> `Utilities` -> `Browse the file system` then find the directory `emma` and open it. Inside, you should be able to see all the files that we uploaded to HDFS.
    <img width="1080" height="227" alt="Screenshot 2026-04-23 at 20 37 07" src="https://github.com/user-attachments/assets/dc21cf8c-3cea-4d65-a71d-409b38ab7020" />
    <img width="1391" height="649" alt="Screenshot 2026-04-23 at 20 38 42" src="https://github.com/user-attachments/assets/d2faa09a-1887-45bd-84ba-63732b25746e" />
    <img width="1277" height="660" alt="Screenshot 2026-04-23 at 20 39 12" src="https://github.com/user-attachments/assets/9906af7f-9fae-4c33-91cf-43ccaf28d636" />
    
  
### Step 4: Integrate the Java application. The assignment work. 
- Let's create additional directories:
    - Create the package to hold the Java code: `src/polyu/bigdata`  and inside, create a file: `WordCountStartsWithA.java`. You can run this command: `mkdir -p src/polyu/bigdata && touch src/polyu/bigdata/WordCountStartsWithA.java` inside the file, and add the code.
          ```
      
                package polyu.bigdata;
                import java.io.IOException;
                import java.util.StringTokenizer;
                
                import org.apache.hadoop.conf.Configuration;
                import org.apache.hadoop.fs.Path;
                import org.apache.hadoop.io.IntWritable;
                import org.apache.hadoop.io.Text;
                import org.apache.hadoop.mapreduce.Job;
                import org.apache.hadoop.mapreduce.Mapper;
                import org.apache.hadoop.mapreduce.Reducer;
                import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
                import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

                public class WordCountStartsWithA {
                
                  //Mapper which implement the mapper() function
                  //Exercise 3: Count only words starting with 'a'
                  public static class TokenizerMapper extends Mapper<Object, Text, Text, IntWritable> {
                
                    private final static IntWritable one = new IntWritable(1);
                    private Text word = new Text();
                
                    public void map(Object key, Text value, Context context) throws IOException, InterruptedException {
                      StringTokenizer itr = new StringTokenizer(value.toString());
                      while (itr.hasMoreTokens()) {
                        String token = itr.nextToken();
                        // Filter: only count words starting with 'a' or 'A'
                        if (token.startsWith("a") || token.startsWith("A")) {
                          word.set(token);
                          context.write(word, one);
                        }
                      }
                    }
                  }
                
                  //Reducer which implement the reduce() function
                  public static class IntSumReducer extends Reducer<Text, IntWritable, Text, IntWritable> {
                    private IntWritable result = new IntWritable();
                
                    public void reduce(Text key, Iterable<IntWritable> values, Context context) throws IOException, InterruptedException {
                      int sum = 0;
                      for (IntWritable val : values) {
                        sum += val.get();
                      }
                      result.set(sum);
                      context.write(key, result);
                    }
                  }
                
                  //Driver class to specific the Mapper and Reducer
                  public static void main(String[] args) throws Exception {
                    Configuration conf = new Configuration();
                    Job job = Job.getInstance(conf, "word count starts with a");
                    job.setJarByClass(WordCountStartsWithA.class);
                    job.setMapperClass(TokenizerMapper.class);
                    job.setReducerClass(IntSumReducer.class);
                    job.setOutputKeyClass(Text.class);
                    job.setOutputValueClass(IntWritable.class);
                    job.setMapOutputKeyClass(Text.class);
                    job.setMapOutputValueClass(IntWritable.class);
                    FileInputFormat.addInputPath(job, new Path(args[0]));
                    FileOutputFormat.setOutputPath(job, new Path(args[1]));
                    System.exit(job.waitForCompletion(true) ? 0 : 1);
                  }
                }

          ```
- After that, create another directory in the project and call it `jars`; it will be used to hold the compiled Java files that we can upload to Hadoop and let it execute them for our analysis.
- After that, we need to compile our Java program. For that, execute the following script:
     ```
     #!/bin/bash
    mkdir -p jars && \
    docker cp src/polyu namenode:/tmp/ && \
    docker exec namenode bash -c "cd /tmp && export HADOOP_CLASSPATH=\$(hadoop classpath) && javac -classpath \$HADOOP_CLASSPATH polyu/bigdata/WordCountStartsWithA.java && jar -cf WordCountStartsWithA.jar polyu/bigdata/*.class" && \
    docker cp namenode:/tmp/WordCountStartsWithA.jar jars/wordcount-startswith-a.jar && \
    docker exec namenode rm -rf /tmp/polyu /tmp/*.jar
     ```

- If the above step is successful. We can now execute the program from Hadoop to perform the analysis. Run the following command.
    ```
    #!/bin/bash
  docker cp jars namenode:/tmp/ && \
  docker exec namenode hdfs dfs -rm -r -f /output/wordcount-startswith-a 2>/dev/null && \
  docker exec namenode bash -c "hadoop jar /tmp/jars/wordcount-startswith-a.jar polyu.bigdata.WordCountStartsWithA /emma /output/wordcount-startswith-a" && \
  docker exec namenode hdfs dfs -cat /output/wordcount-startswith-a/part-r-00000 | head -20
    ```
    You should see a screen similar to this one if this is successful. It should show a short report of the analysis
     <img width="750" height="587" alt="Screenshot 2026-04-23 at 21 26 56" src="https://github.com/user-attachments/assets/56b32793-17bf-4c15-856a-7dc458190f9a" />

  
      

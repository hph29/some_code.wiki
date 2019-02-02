# Bean

1. **Apache Beam is an open source, unified model for defining both batch and streaming data-parallel processing pipelines**. Using one of the open source Beam SDKs, you build a program that defines the pipeline.

2. The pipeline is then executed by one of Beam’s supported distributed processing back-ends, which include _Apache Apex_, _Apache Flink_, _Apache Spark_, and _Google Cloud Dataflow_.

3. Beam is particularly useful for _Embarrassingly Parallel_ data processing tasks, in which the problem can be decomposed into many smaller bundles of data that can be processed independently and in parallel. You can also use Beam for Extract, Transform, and Load (ETL) tasks and pure data integration.

4. In parallel computing, an **embarrassingly parallel** workload or problem (also called perfectly parallel or pleasingly parallel) is one where little or no effort is needed to separate the problem into a number of parallel tasks. This is often the case where there is little or no dependency or need for communication between those parallel tasks, or for results between them.

5. The Beam SDKs provide a unified programming model that can represent and transform data sets of any size, whether the input is a finite data set from a batch data source, or an infinite data set from a streaming data source. The Beam SDKs use the same classes to represent both bounded and unbounded data, and the same transforms to operate on that data. You use the Beam SDK of your choice to build a program that defines your data processing pipeline for _java_, _go_ and _python_.

6. Beam currently supports Runners that work with the following distributed processing back-ends:
    - Apache Apex
    - Apache Flink
    - Apache Gearpump
    - Apache Samza
    - Apache Spark
    - Google Cloud Dataflow

7. To use Beam, you need to first create a driver program using the classes in one of the Beam SDKs. Your driver program defines your pipeline, including all of the inputs, transforms, and outputs; it also sets execution options for your pipeline (typically passed in using command-line options). These include the Pipeline Runner, which, in turn, determines what back-end your pipeline will run on.

8. The Beam SDKs provide a number of abstractions that simplify the mechanics of large-scale distributed data processing. The same Beam abstractions work with both batch and streaming data sources. When you create your Beam pipeline, you can think about your data processing task in terms of these abstractions. They include:
    - **Pipeline**: A Pipeline encapsulates your entire data processing task, from start to finish. This includes reading input data, transforming that data, and writing output data. All Beam driver programs must create a Pipeline. When you create the Pipeline, you must also specify the execution options that tell the Pipeline where and how to run.
    - **PCollection**: A PCollection represents a distributed data set that your Beam pipeline operates on. The data set can be _bounded_, meaning it comes from a fixed source like a file, or _unbounded_, meaning it comes from a continuously updating source via a subscription or other mechanism. Your pipeline typically creates an initial PCollection by reading data from an external data source, but you can also create a PCollection from in-memory data within your driver program. From there, PCollections are the inputs and outputs for each step in your pipeline. (? RDD)
    - **PTransform**: A PTransform represents a data processing operation, or a step, in your pipeline. Every PTransform takes one or more PCollection objects as input, performs a processing function that you provide on the elements of that PCollection, and produces zero or more output PCollection objects.
    - **I/O transforms**: Beam comes with a number of “IOs” - library PTransforms that read or write data to various external storage systems.

9. A typical Beam driver program works as follows:
    1. Create a _Pipeline_ object and set the pipeline execution options, including the Pipeline Runner.
    2. Create an initial _PCollection_ for pipeline data, either using the IOs to read data from an external storage system, or using a Create transform to build a PCollection from in-memory data.
    3. Apply _PTransforms_ to each *PCollection*. Transforms can change, filter, group, analyze, or otherwise process the elements in a PCollection. A transform creates a new output PCollection without modifying the input collection. A typical pipeline applies subsequent transforms to the each new output PCollection in turn until processing is complete. However, note that a pipeline does not have to be a single straight line of transforms applied one after another.
      - _think of PCollections as variables and PTransforms as functions applied to these variables: the shape of the pipeline can be an arbitrarily complex processing graph._
    4. Use _IOs_ to write the final, transformed PCollection(s) to an external source.
    5. **Run** the pipeline using the designated _Pipeline Runner_.

10. Setting PipelineOptions from command-line arguments.
```java
PipelineOptions options = PipelineOptionsFactory.fromArgs(args).withValidation().create();
```
This interprets command-line arguments that follow the format: `--<option>=<value>`

11. Each data source adapter has a `Read` transform; to read, you must apply that transform to the Pipeline object itself. `TextIO.Read` , for example, reads from an external text file and returns a PCollection whose elements are of type String, each String represents one line from the text file.
```java
PCollection<String> lines = p.apply("ReadMyFile", TextIO.read().from("protocol://path/to/some/inputData.txt"));
```

12. You can also create a PCollection from an in-memory Java Collection, you use the Beam-provided `Create` transform.
```Java
p.apply(Create.of(LINES)).setCoder(StringUtf8Coder.of())
```

13. A PCollection is
    - Wwned by the specific Pipeline object for which it is created; multiple pipelines cannot share a PCollection.
    - Immutable.
    - Does not support random access to individual elements.
    - Can be either bounded or unbounded in size.
    - Has an associated intrinsic `timestamp`.
      -
14. To invoke a transform, you must apply it to the input PCollection:
```
[Final Output PCollection] = [Initial Input PCollection]
.apply([First Transform])
.apply([Second Transform])
.apply([Third Transform])
```

15. However, note that a transform does not consume or otherwise alter the input collection-remember that a PCollection is immutable by definition. This means that you can apply multiple transforms to the same input PCollection to create a branching pipeline.

16. Beam provides the following core transforms, each of which represents a different processing paradigm:
    - ParDo
    - GroupByKey
    - CoGroupByKey
    - Combine
    - Flatten
    - Partition

17. `ParDo` is a Beam transform for generic parallel processing. The ParDo processing paradigm *is similar to the “Map”* phase of a Map/Shuffle/Reduce-style algorithm: a ParDo transform considers each element in the input PCollection, performs some processing function (your user code) on that element, and emits zero, one, or multiple elements to an output PCollection.
    ```java
    // The input PCollection of Strings
    PCollection<String> words = ...;

    // The DoFn to perform on each element in the input PCollection.
    static class ComputeWordLengthFn extends DoFn<String, Integer> {
      @ProcessElement
      public void processElement(@Element String word, OutputReceiver<Integer> out) {
        // Use OutputReceiver.output to emit the output element.
        out.output(word.length());
      }
    }

    // Apply a ParDo to the PCollection "words" to compute lengths for each word.
    PCollection<Integer> wordLengths = words.apply(
        ParDo
        .of(new ComputeWordLengthFn())); // The DoFn to perform on each element, which we define above.
    ```

18. The `DoFn` object that you pass to `ParDo` contains the processing logic that gets applied to the elements in the input collection. When you use Beam, often the most important pieces of code you’ll write are these `DoFns` they’re what define your pipeline’s exact data processing tasks.For each `DoFn`:
    - Your function object must be *serializable*.
    - Your function object must be *thread-compatible*, and be aware that the Beam SDKs are not thread-safe.
    - It’s recommended that you make your function object *idempotent* that is, that it can be repeated or retried as often as necessary without causing unintended side effects.

19. *The Beam SDKs are not thread-safe.* If you create your own threads in your user code, you must provide your own synchronization. Note that static members in your function object are not passed to worker instances and that multiple instances of your function may be accessed from different threads.

20. In addition to the main input PCollection, you can provide additional inputs to a ParDo transform in the form of _side inputs_.

```java
  PCollection<String> words = ...;

  // A PCollection of word lengths that we'll combine into a single value.
  PCollection<Integer> wordLengths = ...; // Singleton PCollection

  // Create a singleton PCollectionView from wordLengths using Combine.globally and View.asSingleton.
  final PCollectionView<Integer> maxWordLengthCutOffView =
     wordLengths.apply(Combine.globally(new Max.MaxIntFn()).asSingletonView());


  // Apply a ParDo that takes maxWordLengthCutOffView as a side input.
  PCollection<String> wordsBelowCutOff =
  words.apply(ParDo
      .of(new DoFn<String, String>() {
          public void processElement(@Element String word, OutputReceiver<String> out, ProcessContext c) {
            // In our DoFn, access the side input.
            int lengthCutOff = c.sideInput(maxWordLengthCutOffView);
            if (word.length() <= lengthCutOff) {
              out.output(word);
            }
          }
      }).withSideInputs(maxWordLengthCutOffView)
  );

```

21. `GroupByKey` is a Beam transform for processing collections of key/value pairs. It’s a parallel reduction operation, analogous to the Shuffle phase of a Map/Shuffle/Reduce-style algorithm.

22. If you are using unbounded PCollections, you must use either _non-global windowing_ or an _aggregation trigger_ in order to perform a GroupByKey or CoGroupByKey. This is because a bounded `GroupByKey` or `CoGroupByKey` must wait for all the data with a certain key to be collected, but with unbounded collections, the data is unlimited. Windowing and/or triggers allow grouping to operate on logical, finite bundles of data within the unbounded data streams. Otherwise, Beam generates an `IllegalStateException error` at pipeline construction time.

23. `CoGroupByKey` performs a relational join of two or more key/value `PCollections` that have the same key type.

24. In the Beam SDK for Java, `CoGroupByKey` accepts a tuple of keyed PCollections (`PCollection<KV<K, V>>`) as input. For type safety, the SDK requires you to pass each `PCollection` as part of a `KeyedPCollectionTuple`. You must declare a `TupleTag` for each input `PCollection` in the `KeyedPCollectionTuple` that you want to pass to `CoGroupByKey`. As output, `CoGroupByKey` returns a `PCollection<KV<K, CoGbkResult>>`, which groups values from all the input `PCollections` by their common keys. Each key (all of type K) will have a different `CoGbkResult`, which is a map from `TupleTag<T>` to `Iterable<T>`. You can access a specific collection in an `CoGbkResult `object by using the `TupleTag` that you supplied with the initial collection.

```java
final List<KV<String, String>> emailsList =
    Arrays.asList(
        KV.of("amy", "amy@example.com"),
        KV.of("carl", "carl@example.com"),
        KV.of("julia", "julia@example.com"),
        KV.of("carl", "carl@email.com"));

final List<KV<String, String>> phonesList =
    Arrays.asList(
        KV.of("amy", "111-222-3333"),
        KV.of("james", "222-333-4444"),
        KV.of("amy", "333-444-5555"),
        KV.of("carl", "444-555-6666"));

PCollection<KV<String, String>> emails = p.apply("CreateEmails", Create.of(emailsList));
PCollection<KV<String, String>> phones = p.apply("CreatePhones", Create.of(phonesList));

final TupleTag<String> emailsTag = new TupleTag<>();
final TupleTag<String> phonesTag = new TupleTag<>();

final List<KV<String, CoGbkResult>> expectedResults =
    Arrays.asList(
        KV.of(
            "amy",
            CoGbkResult.of(emailsTag, Arrays.asList("amy@example.com"))
                .and(phonesTag, Arrays.asList("111-222-3333", "333-444-5555"))),
        KV.of(
            "carl",
            CoGbkResult.of(emailsTag, Arrays.asList("carl@email.com", "carl@example.com"))
                .and(phonesTag, Arrays.asList("444-555-6666"))),
        KV.of(
            "james",
            CoGbkResult.of(emailsTag, Arrays.asList())
                .and(phonesTag, Arrays.asList("222-333-4444"))),
        KV.of(
            "julia",
            CoGbkResult.of(emailsTag, Arrays.asList("julia@example.com"))
                .and(phonesTag, Arrays.asList())));

PCollection<KV<String, CoGbkResult>> results =
    KeyedPCollectionTuple.of(emailsTag, emails)
        .and(phonesTag, phones)
        .apply(CoGroupByKey.create());

PCollection<String> contactLines =
    results.apply(
        ParDo.of(
            new DoFn<KV<String, CoGbkResult>, String>() {
              @ProcessElement
              public void processElement(ProcessContext c) {
                KV<String, CoGbkResult> e = c.element();
                String name = e.getKey();
                Iterable<String> emailsIter = e.getValue().getAll(emailsTag);
                Iterable<String> phonesIter = e.getValue().getAll(phonesTag);
                String formattedResult =
                    Snippets.formatCoGbkResults(name, emailsIter, phonesIter);
                c.output(formattedResult);
              }
            }));

final List<String> formattedResults =
    Arrays.asList(
        "amy; ['amy@example.com']; ['111-222-3333', '333-444-5555']",
        "carl; ['carl@email.com', 'carl@example.com']; ['444-555-6666']",
        "james; []; ['222-333-4444']",
        "julia; ['julia@example.com']; []");

```

25. `Combine` is a Beam transform for combining collections of elements or values in your data. `Combine` has variants that work on entire `PCollections`, and some that combine the values for each key in PCollections of key/value pairs.

26. Advanced combinations using `CombineFn`, you need to define:
    1. _Create Accumulator_ creates a new “local” accumulator.
    2. _Add Input_ adds an input element to an accumulator, returning the accumulator value.
    3. _Merge Accumulators_ merges several accumulators into a single accumulator.
    4. _Extract Output_ performs the final computation

```java
public class AverageFn extends CombineFn<Integer, AverageFn.Accum, Double> {
  public static class Accum {
    int sum = 0;
    int count = 0;
  }

  @Override
  public Accum createAccumulator() { return new Accum(); }

  @Override
  public Accum addInput(Accum accum, Integer input) {
      accum.sum += input;
      accum.count++;
      return accum;
  }

  @Override
  public Accum mergeAccumulators(Iterable<Accum> accums) {
    Accum merged = createAccumulator();
    for (Accum accum : accums) {
      merged.sum += accum.sum;
      merged.count += accum.count;
    }
    return merged;
  }

  @Override
  public Double extractOutput(Accum accum) {
    return ((double) accum.sum) / accum.count;
  }
}
```

27. A `PCollectionView<T>` is an immutable view of a `PCollection` as a value of type T that can be accessed as a side input to a `ParDo` transform.
28. Combining values in a keyed PCollection: After creating a keyed PCollection (for example, by using a `GroupByKey` transform), a common pattern is to combine the collection of values associated with each key into a single, merged value.

```java
PCollection<KV<String, Double>> salesRecords = ...;
PCollection<KV<String, Double>> totalSalesPerPerson = salesRecords.apply(Combine.<String, Double, Double>perKey(new Sum.SumDoubleFn()));
```

29. `Flatten` and is a Beam transform for `PCollection` objects that store the same data type. `Flatten` merges multiple `PCollection` objects into a single logical `PCollection`.

```java
PCollection<String> pc1 = ...;
PCollection<String> pc2 = ...;
PCollection<String> pc3 = ...;
PCollectionList<String> collections = PCollectionList.of(pc1).and(pc2).and(pc3);
PCollection<String> merged = collections.apply(Flatten.<String>pCollections());
```

30. `Partition` is a Beam transform for `PCollection` objects that store the same data type. `Partition` splits a single `PCollection` into a fixed number of smaller collections.

```java
PCollection<Student> students = ...;
// Split students up into 10 partitions, by percentile:
PCollectionList<Student> studentsByPercentile =
    students.apply(Partition.of(10, new PartitionFn<Student>() {
        public int partitionFor(Student student, int numPartitions) {
            return student.getPercentile()  // 0..99
                 * numPartitions / 100;
        }}));

// You can extract each partition from the PCollectionList using the get method, as follows:
PCollection<Student> fortiethPercentile = studentsByPercentile.get(4);
```

31. Transforms can have a nested structure, where a complex transform performs multiple simpler transforms (such as more than one ParDo, Combine, GroupByKey, or even other composite transforms). These transforms are called **composite transforms**. Nesting multiple transforms inside a single composite transform can make your code more modular and easier to understand.

```java
public static class CountWords extends PTransform<PCollection<String>, PCollection<KV<String, Long>>> {
    @Override
    public PCollection<KV<String, Long>> expand(PCollection<String> lines) {

      // Convert lines of text into individual words.
      PCollection<String> words = lines.apply(
          ParDo.of(new ExtractWordsFn()));

      // Count the number of times each word occurs.
      PCollection<KV<String, Long>> wordCounts =
          words.apply(Count.<String>perElement());

      return wordCounts;
    }
  }
```

32. IO read & write:
```java
PCollection<String> lines = p.apply(TextIO.read().from("gs://some/inputData.txt"));
output.apply(TextIO.write().to("gs://some/outputData"));
```

33. read from and write to multiple location:
```java
p.apply(“ReadFromText”, TextIO.read().from("protocol://my_bucket/path/to/input-*.csv");
records.apply("WriteToText", TextIO.write().to("protocol://my_bucket/path/to/numbers").withSuffix(".csv"));
```

34. When Beam runners execute your pipeline, they often need to materialize the intermediate data in your `PCollections`, which requires converting elements to and from byte strings. The Beam SDKs use objects called `Coders` to describe how the elements of a given `PCollection` may be encoded and decoded.

35. The Beam SDKs require a coder for every PCollection in your pipeline. In most cases, the Beam SDK is able to automatically infer a Coder for a PCollection based on its element type or the transform that produces it, however, in some cases the pipeline author will need to specify a Coder explicitly, or develop a Coder for their custom type.

36. Each pipeline object has a `CoderRegistry`. The `CoderRegistry` represents a mapping of Java types to the default coders that the pipeline should use for `PCollections` of each type.

```java
PipelineOptions options = PipelineOptionsFactory.create();
Pipeline p = Pipeline.create(options);

CoderRegistry cr = p.getCoderRegistry();
cr.registerCoder(Integer.class, BigEndianIntegerCoder.class);
```

37. Annotating a custom data type with a default coder:
```java
@DefaultCoder(AvroCoder.class)
public class MyCustomDataType {
  ...
}
```

## Execution Models

1. The serialization and communication of elements between machines is one of the most expensive operations in a distributed execution of your pipeline. Avoiding this serialization may require re-processing elements after failures or may limit the distribution of output to other machines.

2.  The serialization and communication of elements between machines is one of the most expensive operations in a distributed execution of your pipeline. Avoiding this serialization may require re-processing elements after failures or may limit the distribution of output to other machines.

3. A runner may decide to transfer elements between transforms in a variety of ways, such as:
    1. Routing elements to a worker for processing as part of a grouping operation. This may involve serializing elements and grouping or sorting them by their key.
    2. Redistributing elements between workers to adjust parallelism. This may involve serializing elements and communicating them to other workers.
    3. Using the elements in a side input to a ParDo. This may require serializing the elements and broadcasting them to all the workers executing the ParDo.
    4. Passing elements between transforms that are running on the same worker. This may allow the runner to avoid serializing elements; instead, the runner can just pass the elements in memory.

4. Instead of processing all elements simultaneously, the elements in a PCollection are processed in bundles. **The division of the collection into bundles is arbitrary and selected by the runner**.

5. The maximum parallelism for a transform depends on the number of elements in the collection.

6. If processing of an element within a bundle fails, the entire bundle fails. The elements in the bundle must be retried (otherwise the entire pipeline fails), although they do not need to be retried with the same bundling.

7. Note that the retry does not necessarily happen on the same worker as the original processing attempt.

8. All DoFns that experience coupled failures are terminated and must be torn down since they aren’t following the normal DoFn lifecycle. Executing transforms this way allows a runner to avoid persisting elements between transforms, saving on persistence costs.

## Windowing

1. `Windowing` subdivides a PCollection according to the timestamps of its individual elements.

2. A related concept, called `triggers`, determines when to emit the results of aggregation as unbounded data arrives.

3. Beam’s default windowing behavior is to assign all elements of a PCollection to a single, global window and discard late data, even for unbounded PCollections. Before you use a grouping transform such as GroupByKey on an unbounded PCollection, you must do at least one of the following:
    - Set a non-global windowing function. See Setting your PCollection’s windowing function.
    - Set a non-default trigger. This allows the global window to emit results under other conditions, since the default windowing behavior (waiting for all data to arrive) will never occur.
    - If you don’t set a non-global windowing function or a non-default trigger for your unbounded PCollection and subsequently use a grouping transform such as GroupByKey or Combine, your pipeline will generate an error upon construction and your job will fail.

4. ![](https://beam.apache.org/images/windowing-pipeline-unbounded.png)

5. The windowing function has no effect on the ParDo transform, because the windows are not actually used until they’re needed for the GroupByKey. Subsequent transforms, however, are applied to the result of the GroupByKey – **data is grouped by both key and window.**

6. You can use windowing with fixed-size data sets in bounded PCollections. However, note that windowing considers only the implicit timestamps attached to each element of a PCollection, and data sources that create fixed data sets (such as TextIO) assign the same timestamp to every element. **This means that all the elements are by default part of a single, global window.**

7. A sliding time window also represents time intervals in the data stream; however, sliding time windows can overlap. For example, each window might capture five minutes worth of data, but a new window starts every ten seconds. The frequency with which sliding windows begin is called the **period**. Therefore, our example would have a window duration of five minutes and a period of ten seconds.

8. Beam tracks a `watermark`, which is the system’s notion of when all data in a certain window can be expected to have arrived in the pipeline. Data that arrives with a timestamp after the watermark is considered late data.

9. For simplicity, we’ve assumed that we’re using a very straightforward watermark that estimates the lag time. **In practice, your PCollection’s data source determines the watermark, and watermarks can be more precise or complex.**

10. When you set ``.withAllowedLateness` on a `PCollection`, that allowed lateness propagates forward to any subsequent PCollection derived from the first PCollection you applied allowed lateness to.

11. Beam’s default windowing configuration tries to determines when all data has arrived (based on the type of data source) ??? HOW ??? and then advances the watermark past the end of the window. This default configuration does not allow late data.

12. When collecting and grouping data into windows, Beam uses `triggers` to determine when to emit the aggregated results of each window (referred to as a pane). If you use Beam’s default windowing configuration and default trigger, Beam outputs the aggregated result when it estimates all data has arrived, and discards all subsequent data for that window.

13. At a high level, triggers provide two additional capabilities compared to simply outputting at the end of a window:
    - Triggers allow Beam to emit early results, before all the data in a given window has arrived. For example, emitting after a certain amouint of time elapses, or after a certain number of elements arrives.
    - Triggers allow processing of late data by triggering after the event time watermark passes the end of the window.

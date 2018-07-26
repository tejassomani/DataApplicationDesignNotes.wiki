From Book - 
[Designing Data Intensive Applications](https://www.amazon.com/Designing-Data-Intensive-Applications-Reliable-Maintainable/dp/1449373321/ref=sr_1_1?ie=UTF8&qid=1532480515&sr=8-1&keywords=design+data+intensive+applications)

## Items to Consider
1) Reliability - Hardware Faults, Software failures, Human Errors

2) Scalability - Dealing with Increasing load. Example: Twitter - Home timelines

3) Performance - throughput(number of records we can process per seconds) ->  batch systems like Hadoop 
                 response time (time between client sending request and getting response) -> web service/UI      

Latency and response time are often used synonymously, but they are not the same. 
> The response time is what the client sees: besides the actual time to process the request (the service time), it includes network delays and queueing delays. 
> Latency is the duration that a request is waiting to be handled—during which it is latent, await‐ ing service

Response time - > Mean (avg not a very good metric/indicator) 
                  Median - 50th percentile
In order to figure out how bad your outliers are, you can look at higher percentiles: the 95th, 99th, and 99.9th percentiles are common (abbreviated p95, p99, and p999). They are the response time thresholds at which 95%, 99%, or 99.9% of requests are faster than that particular threshold. For example, **if the 95th percentile response time is 1.5 seconds, that means 95 out of 100 requests take less than 1.5 seconds, and 5 out of 100 requests take 1.5 seconds or more**

Head-line blocking -> it only takes a small number of slow requests to hold up the processing of subsequent requests—an effect.
If you want to add response time percentiles to the monitoring dashboards for your services, you need to efficiently calculate them on an ongoing basis. For example, you may want to keep a rolling window of response times of requests in the last 10 minutes. Every minute, you calculate the median and various percentiles over the values in that window and plot those metrics on a graph.

## Data Modeling
For one-to-many relationships (tree-structured data) or no relationships between records, the document model works well.
For highly interconnected data (many to many relationships), the document model is awkward, the relational model is acceptable, and graph models are the most natural

**Document Databases are schema-on-read**. The structure of the data is implicit, and only interpreted when the data is read. (Dynamic type checking - runtime)
Advantages: 
1) each document doesn't need to have the same structure
2) storage locality in case where entire/most document needs to be accessed by application (unlike relational db's where the joins can be complex and time consuming) 

Disadv:
1) The locality advantage applies if you need large parts of the document at same time. The DB needs to load the entire document, even if only a small portion is accessed.
Update Document -> the entire document needs to be rewritten
generally, only updates that don't change the encoded size can be performed in-place (so try to avoid writes that increase the size of the document).

**Relational Databases are schema-on-write** - like, static type checking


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

## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-metrics-v1+json
**Parent Type** | [[ozpIwc-base-object-v1+json]]

## Description

## Fields
Field           | Content  |  Value   | Description
----------------|:--------:|:--------:|-------------------------
timestamp       |  number  | required | The time these values were gathered in milliseconds since epoch.
link.describes  |  URI     | optional | The resource that this packet of metrics describes.
metrics         |  object  | required | List of metrics where key is the metric name.
metrics.*.type  |  string  | required | The type of this metric (gauge, meter, counter, histogram, timer)
metrics.*.unit  |  string  | optional | The unit of measurement for the numbers.
metrics.*.value |  object  | required | A set of key/value pairs for each metric.

## Sample
    {
      "timestamp" : 1112334455,
      link: {
        "describes" : "names.api/address/1234556.aabbcc"
      },
      "metrics" : {
        "namesApi.throughput": {
          type: "timer",
          unit: "call",
          value: {
            "percentile_99" : 100.123,
            "percentile_90" : 90.123,
            "median" : 50,
            "percentile_25" : 25,
            "rate_15m" : 500,
            "rate_1m" : 100
          }
        },
        "namesApi.otherMetric" : { /*...*/ }
      }
    }
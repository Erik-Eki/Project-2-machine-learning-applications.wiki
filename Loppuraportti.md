Project studies 2 Machine Learning Applications: Report
===


----

In this project course, we will continue to develop our operations in utilizing the Scrum Framework in distributed software development. We take advantage of a dataset related to indoor positioning, but not the same one we used in the Project Studies 1 course.

---

## Schedule

----

We started the project 7th of october, week 41. The project ends 16th of december on week 51. So we have done this project for 10 weeks now.

We all clocked our working hours on clockify.me


---

## Dataplatform


----

We were to create and benchmark different databases and pick one that would suit our needs the best.
The databases in question:
- MariaDB
- InfluxDB
- TimescaleDB
- YugabyteDB
- CockroachDB

----

## A variety of different tests were done for the benchmarks:

----





![](https://gitlab.dclabra.fi/wiki/uploads/upload_2938a2a0caf24ebedb22b72b66616307.png)

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_bb7b26e902093934849dc13ea72f3577.png)


----


We ended up picking **MariaDB**, due to it's *ease of use* and *quick queries*. Much of what we're doing on this project is mass-query, so it fits us.

If this was going to go for an actual application, we'd probably pick CockroachDB or Timescale, because they have much better writing and querying speeds than MariaDB.

---

# Data preprocessing

----

Here is what the data looks like at the start before we do anything to it:

![](https://gitlab.dclabra.fi/wiki/uploads/upload_5eb1f56d5187b134cb648d21d59660b1.png)


----



First, let's see what the nodes look like:

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_c81cbd78694b764c32513ec09000d923.png)

----

At first, node_id's were in pretty long form so we wanted to change them so they are now in numbers from zero to 31.

As we can see, 13,17,26, and 31 are particularly bad, so we will outright drop them on the spot.

----

Also the timestamp is not at the right form so we have to change it and also add the right time zone.

![](https://gitlab.dclabra.fi/wiki/uploads/upload_c47defc81be5ec45a3643a689d3f6393.png)

----

After cleaning it looks like this:

![](https://gitlab.dclabra.fi/wiki/uploads/upload_9dfd8e5e79f5c8ed4e98c3639b57d278.png)

----

Lastly we drop the z and q values since they are not useful to us in this project.

----

# Histogram:

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_dd8bcdfb18f9dde09a920cb60037b17d.png)

---

## Outliers

----

Deleting outliers
An outlier, in this data, would be data points that appear to go outside the actual trading area.
- We remove outliers using:
    1. **Z-score**
    2. **LocalOutlierFactory**
    3. **A custom algorithm** that calculates **the speed** of a data point and **deletes** it if it's going **too fast**.

----

1. Z-score
    ![](https://gitlab.dclabra.fi/wiki/uploads/upload_a1fbf9d9808de4f485cd705b966df2d2.png)

----

2. LocalOutlierFactor
    
    ![](https://gitlab.dclabra.fi/wiki/uploads/upload_9f2469c6a95830f04764181a60e8b533.png)

----

3. Velocity cleaning

![](https://gitlab.dclabra.fi/wiki/uploads/upload_bad7ebab9a6d1c139274fd0d843144c9.png)

----

We also tested Isolation Forest but it ended up deleting too much useful data.

![](https://gitlab.dclabra.fi/wiki/uploads/upload_333248c7cb3e93b9aa8aa7bb4637b773.png)

---

## Data discretization

----

Discretizating the data to create a grid

In essence, the continuous-valued x, y, z positions are to be discretized to **"finite length"**, thus all data processing will be easier in the future.
    - We use the formula ```ID = Y * GRIDsX + X``` to calculate the grid ID:s
    - With the grid IDs, no matter the size of the grid, we can use any grid point by calling its ID.

----

Example of this type of grid's indexing:
||||||
| - | - | - | - | - |
| 20 | 21 | 22 | 23 | 24 |
| 15 | 16 | 17 | 18 | 19 |
| 10 | 11 | 12 | 13 | 14 |
| 5 | 6 | 7 | 8 | 9 |
| 0 | 1 | 2 | 3 | 4 |

----

**Plotting data to grid**

![](https://gitlab.dclabra.fi/wiki/uploads/upload_47153de3be956f303202f8fbe5ea3c5f.png)

---

## Finding routes

----

**A route** is when a node starts from the **start area** and then at some point reaches the **end area**.

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_48146428520ade18ad0dbb8f559f9cc4.png)

----

**Different routes on grid**

![](https://gitlab.dclabra.fi/wiki/uploads/upload_22c79a2e77405cbc3d9fa78cd4a0c1e7.png)

----

**Example of a route**

![](https://gitlab.dclabra.fi/wiki/uploads/upload_77f332ca6e657d26684a42630acc83dd.gif)

---

# Statistics

We have been able to fish a variety of statistics from the data:

----

**A distribution of the data**

![](https://gitlab.dclabra.fi/wiki/uploads/upload_e06e387167fb704fdba79edd8788c1f7.png)

----

**A 3D plot of the distribution**

![](https://gitlab.dclabra.fi/wiki/uploads/upload_438ed46de5ece9fab27290fa96a905d2.png)

----

**How much nodes have been active**
![](https://gitlab.dclabra.fi/wiki/uploads/upload_f2182fa940872aadb8caeea1a4de8260.png)

----

**Where nodes go into "sleep" (Have been in same place for 10 minutes)**
![](https://gitlab.dclabra.fi/wiki/uploads/upload_5eaddc5a9cf3d7c40bb300b5eeada988.png)

----

How many register there are
![](https://gitlab.dclabra.fi/wiki/uploads/upload_1cfc2acb6194966d04218c1def01ca75.png)

----

**How much time have people been in the store**

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_9e6d20c63af217555fbc272e49fb9a85.png)

---

# Clustering

----

**First of all, our features so far:**

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_80e62d0c108deffd42d216de12469839.png)


----

**If we try to cluster routes by, let's say, the route time and the weekday, we get these results:**

----

 ![](https://gitlab.dclabra.fi/wiki/uploads/upload_bb39a3537c038f56610b7c306e1aefc8.png)

----

***The legend shows the routes that are in the cluster.***

***We also tried clustering the routes themselves by the coordinates, to perhaps find some particular areas of the store:***

----

![](https://gitlab.dclabra.fi/wiki/uploads/upload_b2fe8080f7016840103e9650a2a79659.png)

---

# Things we are working on:

----

**Clustering. Here's some DBSCAN testing:**
![](https://gitlab.dclabra.fi/wiki/uploads/upload_af801aaa094dbab40bde6ae4f5a4986c.png)

----

**Correlation matrix:**
![](https://gitlab.dclabra.fi/wiki/uploads/upload_a1394805d9ae3833bd714ec2fe0a31b6.png)

----

**A* pathfinding to fix some of the routes:**
![](https://gitlab.dclabra.fi/wiki/uploads/upload_3c7aaf7db5c8b723dd7a396642a34a40.png)




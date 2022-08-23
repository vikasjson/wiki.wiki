# Installing Elastic Search to centos machine

![Alt Text](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQiOtKuhkffiOmJvkd577o_A2mw89XQ3W0NIi47IgN52WsAZycJ9Q&s)

#### Step 1 - For installing Elasticsearch you need to install the java version >=1.8
###### Java is the primary requirement for installing Elasticsearch on any system
```
sudo yum install java-1.8.0-openjdk.x86_64
```
#### Step 2 – Setup Yum Repository
###### First of all, install GPG key for the elasticsearch rpm packages.
```
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```
#### Step 3 – Then create yum repository file for the elasticsearch. Edit /etc/yum.repos.d/elasticsearch.repo file:
```
sudo nano /etc/yum.repos.d/elasticsearch.repo
```
###### Add below content to above yum repo
```
[Elasticsearch-7]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```
#### Step 4 – Install Elasticsearch
###### After adding yum repository, just install Elasticsearch on CentOS and RHEL system using the following command
```
sudo yum install elasticsearch
```

#### Step 5 – Then enable the elasticsearch service and start it.
```
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
```
##### The ElasticSearch has been successfully installed and running on your CentOS or RHEL system.

#### Step 6 – Run the following command to verify service
```
curl -X GET "localhost:9200/?pretty"
```
##### You will see the results like below:
```
{
  "name" : "tecadmin",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "HY8HoLHnRCeb3QzXnTcmrQ",
  "version" : {
    "number" : "7.4.0",
    "build_flavor" : "default",
    "build_type" : "rpm",
    "build_hash" : "22e1767283e61a198cb4db791ea66e3f11ab9910",
    "build_date" : "2019-09-27T08:36:48.569419Z",
    "build_snapshot" : false,
    "lucene_version" : "8.2.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```


#### For specific version of elasticsearch with rpm follow the below link

https://www.elastic.co/guide/en/elasticsearch/reference/7.8/rpm.html

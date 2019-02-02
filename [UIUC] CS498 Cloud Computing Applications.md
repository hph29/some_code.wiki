# UIUC CS498 Cloud Computing Applications (Part I)

## Module 1 Introduction

What is driving the move toawrds the cloud?

Own information systems BUT Capital investment, Heavy fixed costs, Redundant expenditures, High energy cost, low CPU utilization, Dealing with unreliable hardware , High levels of overcapacity (technology and labor), WHICH MEANS NOT SUSTAINABLE

Cloudonomics
* Utility pricing is good when demand varies over time as is the case of a start up or a seasonal business
* When Utility Premium (Cloud cost/ Owned cost) is less than ratio of Peak demand to Average demand, cloud computing is benefitial

Multiple reasons for cloud adoption
* cloud allows economics
* provide computing and services to users very inexpensively
* save you the problem of building infrastructure
* allows to share data.


***Paravirtualization*** is virtualization in which the guest operating system (the one being virtualized) is aware that it is a guest and accordingly has drivers that, instead of issuing hardware commands, simply issue commands directly to the host operating system. This also includes memory and thread management as well, which usually require unavailable privileged instructions in the processor.

Paravirtualization involves modifying the OS kernel to replace nonvirtualizable instructions with hypercalls that communicate directly with the virtualization layer hypervisor. The hypervisor also provides hypercall interfaces for other critical kernel operations such
as memory management, interrupt handling and time keeping.

![](https://i.imgur.com/VxYP08R.png)

Paravirtualization is different from full virtualization, where the unmodified OS does not know it is virtualized and sensitive OS calls are trapped using binary translation. The value proposition of paravirtualization is in lower virtualization overhead, but the performance advantage of paravirtualization over full virtualization can vary greatly depending on the workload. As paravirtualization cannot support unmodified operating systems (e.g. Windows 2000/XP), its compatibility and portability is poor. Paravirtualization can also introduce significant support and maintainability issues in production environments as it requires deep OS kernel modifications. The open source Xen project is an example of paravirtualization that virtualizes the processor and memory using a modified Linux kernel and virtualizes the I/O using custom guest OS device drivers.

***Full Virtualization*** is virtualization in which the guest operating system is unaware that it is in a virtualized environment, and therefore hardware is virtualized by the host operating system so that the guest can issue commands to what it thinks is actual hardware, but really are just simulated hardware devices created by the host.

![](https://i.imgur.com/Tx3UGNV.png)

Full virtualization translates kernel code to replace nonvirtualizable instructions with new sequences of instructions that have the intended effect on the virtual hardware. Meanwhile, user level code is directly executed on the processor for high performance virtualization. Each virtual machine monitor provides each Virtual Machine with all the services of the physical system, including a virtual BIOS, virtual devices and virtualized memory management.

*Full virtualization offers the best isolation and security for virtual machines, and simplifies migration and portability as the same guest OS instance can run virtualized or on native hardware.* VMware’s virtualization products and Microsoft Virtual Server are examples of full virtualization.

***Hardware Assisted Virtualization*** is a type of Full Virtualization where the microprocessor architecture has special instructions to aid the virtualization of hardware. These instructions might allow a virtual context to be setup so that the guest can execute privileged instructions directly on the processor without affecting the host. Such a feature set is often called a Hypervisor. If said instructions do not exist, Full Virtualization is still possible, however it must be done via software techniques such as Dynamic Recompilation where the host recompiles on the fly privileged instructions in the guest to be able to run in a non-privileged way on the host.

![](https://i.imgur.com/BIWRvwB.png)

Hardware vendors are rapidly embracing virtualization and developing new features to simplify virtualization techniques. First generation enhancements include Intel Virtualization Technology (VT-x) and AMD’s AMD-V which both target privileged instructions with a new CPU execution mode feature that allows the VMM to run in a new root mode below ring 0. As depicted in Figure 7, privileged and sensitive calls are set to automatically trap to the hypervisor, removing the need for either binary translation or paravirtualization. The guest state is stored in Virtual Machine Control Structures (VT-x) or Virtual Machine Control Blocks (AMD-V). Processors with Intel VT and AMD-V became available in 2006, so only newer systems contain these hardware assist features.

There is also a combination of Para Virtualization and Full Virtualization called ***Hybrid Virtualization*** where parts of the guest operating system use paravirtualization for certain hardware drivers, and the host uses full virtualization for other features. This often produces superior performance on the guest without the need for the guest to be completely paravirtualized. An example of this: The guest uses full virtualization for privileged instructions in the kernel but paravirtualization for IO requests using a special driver in the guest. This way the guest operating system does not need to be fully paravirtualized, since this is sometimes not available, but can still enjoy some paravirtualized features by implementing special drivers for the guest.


Module 2 Graded Quiz

1. Which type of virtualization is feasible for the following scenario?
“A service needs to run an unmodified OS on a basic processor.” 
    * :heavy_check_mark: Full virtualization  
    * Para-virtualization

2. Which type of virtualization is feasible for the following scenario?
“A service needs to run an unmodified OS on an advanced processor.”
    * Para-virtualization
    * :heavy_check_mark:Hardware-assisted

3. Which type of virtualization provides better performance for the following scenario?
“Running multiple independent applications sharing same kernel”
    * Hardware-assisted full virtualization
    * :heavy_check_mark:Containers

4. Which type of virtualization provides better performance for the following scenario?
“Running two independent applications, each needs a different version of a * same driver (kernel module)”
    * :heavy_check_mark:Full virtualization
    * Containers

5. Which type of virtualization provides better performance for the following scenario?
“Multiple application with high number of threads and high memory usage”
    * :heavy_check_mark:Para-virtualization
    * Hardware-assisted full virtualization
    * Containers

6. Which type of virtualization provides better performance for the following scenario?
“Application that is easy to migrate to different hardware and operating * system”
    * Containers
    * Hardware-assisted full virtualization
    * :heavy_check_mark:JVM

7. Which type of virtualization is feasible for the following scenario?
“Application that needs different custom operating systems (kernels)”
    * :heavy_check_mark:Hardware-assisted full virtualization
    * Para-virtualization
    * Containers

8. Which type of virtualization provides better performance for the following scenario?
“One application running on a single piece of hardware”
    * :heavy_check_mark:No virtualization
    * JVM
    * Full virtualization
    * Containers

9. Which IaaS technology is more suitable for the following scenario?
“Run application on an in-house datacenter”
    * :heavy_check_mark:OpenStack
    * Google Compute Engine
    * Azure
    * AWS

10. Which IaaS technology is more suitable for the following scenario?
“Diverse portfolio of infrastructures”
    * Azure
    * OpenStack
    * :heavy_check_mark:AWS
    * Google Compute Engine

11. Which PaaS technology is more suitable for the following scenario?
“Integration with Microsoft technologies”
    * OpenStack
    * :heavy_check_mark:Azure
    * Google Compute Engine
    * AWS

12. Which PaaS technology is more suitable for the following scenario?
“Application that needs supports for mapping and advertisement”
    * Azure
    * AWS
    * :heavy_check_mark:Google Compute Engine

# Module 3

***CORBA*** is essentially a design specification for an Object Request Broker (ORB), where an ORB provides the mechanism required for distributed objects to communicate with one another, whether locally or on remote devices, written in different languages, or at different locations on a network.

***Mobile backend as a service (MBaaS)*** , also known as "backend as a service" (BaaS), is a model for providing web app and mobile app developers with a way to link their applications to backend cloud storage and APIs exposed by back end applications while also providing features such as user management, push notifications

***The Intelligent Platform Management Interface (IPMI)*** is a set of computer interface specifications for an autonomous computer subsystem that provides management and monitoring capabilities independently of the host system's CPU, firmware (BIOS or UEFI) and operating system.

***SOAP vs. REST***
You can treat SOAP protocol as predecessor of REST, which has dominated the industry prior REST (first decade of the millennium ). Now days it is rarely used (yet still can be found in many legacy systems) due to its complexity, involvement of WSDL document and based on it proxy/stub artifacts that shape underlying communication framework.

SOAP is a protocol to do remote procedure calls over HTTP by doing a PUT and a GET wrapped in XML. Because SOAP is very simple you want to do more advanced things, But then JAVA is for example needed to code around it. Because this could become very complicated, REST is developed as an architecture to use and to provide a clear way of communicating more complicated scenario's over HTTP between servers. Not sure if i am right, but this is what i understood.

1. Which technology will address the following need?
    * “Send requests to a remote object” :arrow_right: CORBA

2. Which technology will address the following need?
    * “Provides storage backend for web applications” :arror_right: MBaas

3. Which technology will address the following need?
    * “Human readable representation of data” :arrow_right: JSON

4. Which technology will address the following need?
    * “Deploy operating systems on a number of machines”:arrow_right:  IPMI

5. Which technology will address the following need?
    * “Deploy applications on a number of machines”:arrow_right:   MAAS

6. Which technology will address the following need?
    * “Create, Update, Read, and Remove objects over the web”:arrow_right:  REST

7. Which technology will address the following need?
    * “Data representation for (un)marshalling on different machines and programming languages” :arrow_right:  URL

8. Which technology will address the following need?
    * “Turn a machine on and off remotely independent of OS”:arrow_right:  IPMI

9. Which technology will address the following need?
    * “Connect to an operating system remotely”:arrow_right:  SSH

10. Which technology will address the following need?
    * “Boot arbitrary operating system (image) over network":arrow_right:  PXE

11. Which technology will address the following need?
    * “Server side computation which maintains no state about clients” :arrow_right: AWS Lambda

12. If a server is going down, which technology can still serve the existing customers?
    * :arrow_right: MaaS

## Module 4

 ***Ceph*** is a free-software storage platform, implements object storage on a single distributed computer cluster, and provides interfaces for object-, block- and file-level storage.
 
***Apache™ Tez*** is an extensible framework for building high performance batch and interactive data processing applications, coordinated by YARN in Apache Hadoop. Tez improves the MapReduce paradigm by dramatically improving its speed, while maintaining MapReduce’s ability to scale to petabytes of data. Important Hadoop ecosystem projects like Apache Hive and Apache Pig use Apache Tez, as do a growing number of third party data access applications developed for the broader Hadoop ecosystem.

***Swift*** is a highly available, distributed, eventually consistent object/blob store. Organizations can use Swift to store lots of data efficiently, safely, and cheaply.

***Amazon S3***, which was a file, it was really an object storage system that would provide you buckets and you can just put a whole file in it or not. Large and distributed, but it is an object store without performance guarantees and eventually consistency model

And then the second type was block storage based services. So we had ***Amazon EBS, Elastic Block Store, and instance store***, as that kind of mimic a hard drive. Usually small and expensive, used for boot volumes, transactional and NoSQL databases, data warehousing & ETL

***Amazon AWS Glacier***, if you want to actually extend that analogy, it basically mimics a tape drive, hours of latency required.

***Amazon EFS*** designed for enterprise distributed file system, higher latecy than Amazon EBS but still good performance, deplicated on multiple amazon zones,  used for big data and analytics.

## Module 6

1. Question 1
Which guarantee can be relaxed for the following use case?

"Data can be served on a single server."


:heavy_check_mark:Partition tolerance


Availability


Consistency

Question 21
point
2. Question 2
Which guarantee can be relaxed for the following use case?

"Data is too big to be served on a single server, and is not modified after creation."


:heavy_check_mark:Consistency


Partition tolerance


Availability

Question 31
point
3. Question 3
Which guarantee can be relaxed for the following use case?

"Data is too big to be served on a single server and should be queried within a certain time."


Consistency


:heavy_check_mark:Availability


Partition tolerance

Question 41
point
4. Question 4
Which mechanism is the fittest for the following use case?

"Distributed coordination service with a reliable leader node"


HDFS


HBase


Paxos


:heavy_check_mark:ZooKeeper

Question 51
point
5. Question 5
Which mechanism is the fittest for the following use case?

"Distributed coordination service without a reliable leader node"


HDFS


ZooKeeper


:heavy_check_mark:Paxos


HBase

Question 61
point
6. Question 6
You want to build a word count program. Which of the following pseudo-code is the proper Map function for this program? Note that the indenting is not accurate.

"Word Count Program: You have a huge text file that consists of many lines. The goal is to count the number of times each distinct word appears in the file."


Map(key = line, values = uniq_counts):

Sum all 1’s in values list

Emit result (word, sum)


Map(key = line, value = contents):

result = 0;

for each word in value:

result += value;

emit(key, result)


:heavy_check_mark: Map(key = line, value = contents):

for each word in value:

emit intermediate (word, 1)


Map(key, values):

for each value in intermediate values:

value += 1;

emit intermediate(key, values)

Question 71
point
7. Question 7
You want to build a word count program. Which of the following pseudo-code is the proper Reduce function for this program? Note that the indenting is not accurate.

"Word Count Program: You have a huge text file that consists of many lines. The goal is to count the number of times each distinct word appears in the file."


Reduce(key = line, value = contents):

result = 0;

for each word in value:

result += value;

emit(key, result)


Reduce(key, values):

for each value in intermediate values:

value += 1;

emit intermediate(key, values)


Reduce(key = line, value = contents):

for each word in value:

emit intermediate (word, 1)


:heavy_check_mark:Reduce(key = line, values = uniq_counts):

Sum all 1’s in values list

Emit result (word, sum)

Question 81
point
8. Question 8
You want to build an image smoother program. Which of the following is the proper Map function for this program? Note that the indenting is not accurate.

"Image Smoother Program: To smooth an image, use a sliding mask and replace the value of each pixel."


Map(key = x,y value = list of R,G,B)

compute average of R,G,B

emit intermediate(key, average R,G,B)


:heavy_check_mark:Map(key = x,y, value = R,G,B)

emit intermediate(key, value)

Question 91
point
9. Question 9
You want to build an image smoother program. Which of the following is the proper Reduce function for this program? Note that the indenting is not accurate.

"Image Smoother Program: To smooth an image, use a sliding mask and replace the value of each pixel."


:heavy_check_mark:Reduce(key = x,y value = list of R,G,B)

compute average of R,G,B

emit (key, average R,G,B)


Reduce(key = x,y, value = R,G,B)

emit (key, value)

Question 101
point
10. Question 10
Which data model is the best for the following use case?

"A system that needs to reflect a change immediately"


BASE


:arror_right:ACID
**![](https://lh4.googleusercontent.com/xPciduMVywbc0BRph6X9q8KsX-l47kPxNKKxUzaa6ndMmJA6XbjkobQDABH96-DRycJC1Wpp6gVbW64opVvD3LHyHKXAAChkYHBPBZhhSu7Vb45Jsmi6Z3bgIrHcbaCIAWkfSJJX)**
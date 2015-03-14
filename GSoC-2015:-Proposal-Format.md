# Google Summer of Code '15 Student Proposals

GNU Wget participates in Google Summer of Code under the umbrella of the [GNU Project](http://www.google-melange.com/gsoc/org2/google/gsoc2015/gnu). Hence, when submitting your proposal, it is important that you follow the [GNU Student Proposals Guidelines](http://www.gnu.org/software/soc-projects/guidelines.html).

For your reference on what constitutes a good proposal, the following is the one that was selected last year

***

> **Short description**: At the end of the project, the following objectives should be met: Metalink support is completely implemented and functional; concurrent downloads in recursive mode is complete and functional; simultaneous downloads through a mirror list; concurrent downloads of multiple files.

### Your name

XXXX XXXX

### Your email address

XXX@XXXX.XXX

### IRC

XXXXXX

### The name of the project

[GNU Wget] Extend concurrency support in Wget

### Summary

Project suggestion states that at the end of the project, the following objectives should be met:

- Metalink support is completely implemented and functional.

- Concurrent downloads in recursive mode is complete and functional.

- Simultaneous downloads through a mirror list.

- Concurrent downloads of multiple files.

### Benefits

Users will be able to concurrently download multiple files from multiple files or download one file from multiple servers. They will be able to specify Metalink file to download files.

### Deliverables

Some Metalink code will be completely rewritten, most of it will be improved in order to comply with specifications.

Code for concurrent download of a single file through mirror-list and concurrent download of multiple files from multiple servers will be added. Race conditions will be fixed in retrieve_tree() function.

Documentation will be updated with new features.

### Plan

#### Metalink reimplementation

Current implementation of Metalink supports only specific format (version 3.0) of Metalink. It does it partially, for example:

- it doesn't account for the absence of some arguments (they might be optional) resulting in crash,

- priority of available resources is not taken into account - it uses the first one listed,

- hash pieces used for checking correctness of download are completely ignored.

Some entities use newer Metalink 4.0 standard for distribution. Metalink 3.0 and 4.0 are not compatible. While the parsing for both are done by the library libmetalink, which provides the same abstraction for both, some details may vary. One might expect some attribute to be present in 4.0 abstraction, since it's present in 3.0, but that's not the case.

One objective of this project is to reimplement Metalink 3.0 standard and extend it with Metalink 4.0 standard.  Metalink 3.0 will be written with respect to its specification found on http://www.metalinker.org/Metalink_3.0_Spec.txt. Metalink 4.0 will be written with respect to RFC 5854 and RFC 6249 documents.

Second part of the project will implement feature for concurrent download of multiple files. Metalink file can also include multiple files. Feature for downloading them concurrently will also be added.

#### Extend concurrency support

1. Concurrent downloads in recursive mode

Current implementation of concurrent downloads in recursive mode still has some race conditions. An inspection of code shows the source of race conditions is mostly connected to writing to a logfile. Objective here is to find all of them and fix them.

2. Downloading one file through a mirror-list

The implementation of this should be straightforward with the function retrieve_url() already having support for defining segment length. The basic idea is to split into N segments, where N is number of threads. Every thread downloads its own segment from a different server. A server might become unavailable during downloading. For this purpose we keep track of available mirror servers. When a thread exceeds the number of retries, it switches to another server and continues download.

3. Downloading multiple files from multiple servers

Since files are independent from each other, retrieve_url() can be used separately on every file. Each file be downloaded in a separate thread. In case where there are more files than threads, files will be dynamically allocated to available threads using URL queue already implemented in Wget. I.e. when one thread finishes downloading its file, url_dequeue() will be made and another file will be allocated to a now finished thread.

Since a support for concurrent download of a single file will be added beforehand, a possibility where individual file might be downloaded through multiple servers arises. To ensure a user has a maximum control, I suggest having a simple format:

"-G <number_of_files> -Y <number of mirrors for first file> <mirror list for first file> <additional parameters for first file> -Y <number of mirrors for second file> ... -Y"

-G parameter starts environment for multiple files, -Y is a delimiter between files. Having such format allows user to select its own parameter for each file. 

A similar file format to Metalink format could also be introduced. These are just suggestions and are debatable.

### Timeline

Before 19 May: read all about Metalink 3.0/4.0 standard, HTTP standard and get used to git. A design document should be discussed with mentor and fine tune the details with community.

19 May - 1 June: Start working on concurrent backend single file download.  At the end user will be able to download file with some hacks. I still have college duties in this interval so my work hours might be suboptimal.

2 June - 8 June: Create frontend for concurrent single file download. Make sure all the switches do the right clicks in backend.

9 June - 15 June: Fix race conditions with recursive mode.

16 June - 22 June: Break for exams.

23 June - 13 July: Work on backend code for concurrent download of multiple files from multiple servers. Add possibility to download every single file with multiple threads.

14 July - 20 July:  Create frontend for concurrent download of multiple files from multiple servers.

21 July - 3 August: Reimplement current Metalink code to comply with Metalink 3.0 specification. Distinguish (where needed) between Metalink 3.0 and Metalink 4.0, and implement Metalink 4.0 support.

4 August - 17 August: Prepare code for merging and make sure documentation is flawless.

#### Mid-term evaluation

At this point concurrent download of a single file through a mirror-list should be up and working. I'm not completely sure if fixing race conditions in recursive mode will be done by this time, since race conditions can be pesky,

Code will be tested with different number of threads and files to see if it works. I will look into possibility to disconnect a mirror server to see if a thread will properly switch to another mirror server.

### Communication

I will communicate with mentor through email and IRC. I'll talk to him at least once a week. When I complete a self-contained pack of features, I'll be sure to upload patch to mailing list. I will listen to feedback and be sure to follow advices.

### Qualification

I'm familiar with pthreads, OpenMP, CUDA, OpenCL, MPI. I understand and able to apply various concepts in distributed systems and I'm used to work in multi-threaded environments. I'm advanced user of C and I know do's and don'ts. I did some minor projects with it (compression tool, small operating system) and used it with technologies listed above. I've never used git before (except for checkouts) so my goal is to learn at least most useful commands.

Because I like C and distributed systems in general, this project was a natural pick. I haven't worked on any Free Software before and I look forward to this to be a breakthrough.

***

The following is a sample application for the same project that I wrote:


> Organization: GNU Project

> Short description: Adding support to GNU Wget for a wide number of use cases to use concurrent downloads available through HTTP/1.1’s Range Headers. We however refuse to open multiple connections to the same server, unlike some other download accelerators since it causes the server to be overloaded and is also against the recommendations of the HTTP/1.1 protocol as defined in RFC 2616 section 8.1.4.

### Name

Darshit Shah

### Email Id

darnir@gmail.com

### Name of the project

[GNU Wget] Adding Concurrency Support to GNU Wget

### Summary

Adding support to GNU Wget for a wide number of use cases to use concurrent downloads available through HTTP/1.1’s Range Headers. We however refuse to open multiple connections to the same server, unlike some other download accelerators since it causes the server to be overloaded and is also against the recommendations of the HTTP/1.1 protocol as defined in RFC 2616 section 8.1.4.

### Benefits

Extending the concurrency support in GNU Wget will allow the users of Wget to download files, in various use cases, concurrently. With HTTP/1.1 and Range Headers being common place and HTTP/2.0 looming in the near future, concurrent downloads, is an important feature in any network downloading application.

Concurrency support will allow the users to save time by efficiently utilizing their bandwidth to a greater extent which has a transitive effect of lower power consumption. The proposed plan of implementing concurrency will also ensure that servers are not overloaded with multiple connections, but instead they too will benefit from load sharing as multiple mirrors are used to simultaneously download a file.
Deliverables

By the end of this project, the following features should be ready:

1. Support for multi-threaded download of a single file through a specified mirrorlist
2. Support for concurrent downloads of multiple files through a predefined mirrorlist
3. Support for downloading files through metalink, in complete accordance with RFC 6249 which defines how Metalink based traffic should propagate over HTTP.

As can be seen, each stage of the above deliverables builds upon the previous, making this an iterative exercise. Also, in case, for some reason, the project isn’t completed, each milestone defines a working feature set that can be merged into master.

Apart from exceptional stability, Wget’s strength is known to be it’s recursive downloading capabilities. With support for concurrent downloading of multiple files, it shouldn’t be too difficult to extend it such that recursive retrievals are processed in parallel.

### Plan

As part of Google Summer of Code, 2012, some amount of Metalink support and concurrency has already been implemented in Wget and currently exists in origin/parallel-wget. However, that code is known to be prone to several race conditions, unhandled exceptions and other issues which often causes the executable to crash and exit without any graceful errors. Yet, efforts will be made to correct and re-use the already available code rather than rewriting everything from scratch. The API in libmetalink is stable and easy to use. The code in src/metalink.c is also clear and shouldn’t have many issues. The real flaws lie in the implementation of the concurrent download mechanism with several race conditions, some of which can currently be identified through the new Python 3 based Test Suite.

The cleanest way of implementing concurrency would be to piggyback on the url_queue() and url_dequeue() methods being used during recursive retrievals and extending them to support concurrent downloads.

Since I’m currently working towards by Bachelor’s Thesis, my participation and general activity in the community will be hampered until May 15 which is my deadline for submitting and defending the thesis. After said date, I should be able to devote all my time to working on Wget. The proposed schedule of work is provided below:

| Date 	         | Description 	| Comments              |
|----------------|--------------|-----------------------|
| Apr 21         | 	  	| Accepted students list|
| Apr 21 - May 19| Dive into parallel-wget. Understand code and design formal specification for concurrency on bug-wget | Community Bonding Period |
| May 19     |            | Coding Begins |
| May 19 - Jun 3 | Add support for single file concurrency and fix any related bugs | | 	 
| Jun 3 - Jun 23 | Support multiple-file concurrency. Cover both use cases | | 	 
| Jun 23         |              | Mid-Term Evaluation |
| Jun 24 - Jul 11| Utilize already existing code as backbone for concurrent downloads in recursive retrievals| |  	 
| Jul 11 - Jul 26| Fix Metalink support. | |	 
| Jul 26 - Aug 1 | Ensure Metalink 3 and 4 play nicely with each other. | |
| Aug 1 - Aug 11 | Buffer for screw ups, random bugs and races | | 	 
| Aug 11         |                          |Soft Pencils Down Date|
| Aug 11 - Aug 18| Work with git to get a clean merge patch. Add documentation. | |
| Aug 18         |  	| Hard Pencils Down Date|

During the whole process, I shall ensure that the development branch does not diverge from origin by a large amount by constantly merging. This will allow the final merge to be a much lesser painful process. Constant documentation will also be maintained. However, editing of man and info pages is left to the end when creating the merge commits.

### Communication

I am fairly active on the Wget mailing bug-wget and prefer it as a medium of communication. Besides that, meetings with the mentor can be arranged as and when required through IRC.

My nick on IRC is darnir and I am often found lurking on the #wget channel on freenode. Apart from that, I’m always contactable through e-mail which is the preferred mode of communication.

### Qualification

I have been programming in C for the last 6 years and have a decent understanding of the nuances of the language. Apart from an academic understanding, I can work with valgrind and gdb with ease to hunt down and kill any bugs that may appear. I have also been associated with GNU Wget for over the past year and half during which I have fixed numerous bugs and added various features, including, support for HTTP RESTful commands through the --method switch, fixing HTTP 301/302 redirection and others.

As part of Google Summer of Code 2013, I implemented a new Python 3 based Test Suite that employs the parallel test harness in autotools for Wget. This test suite paid off instantly as a number of bugs were identified and fixed. The test suite currently contains a fully functional HTTP Server with support for multiple servers to be spawned on request for testing the concurrent code in Wget.

Since I have been actively associated with Wget even after the last GSoC program ended, I have a good understanding of the codebase as it currently stands and can begin hacking on the source within minutes.
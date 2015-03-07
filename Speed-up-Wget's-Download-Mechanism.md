# Speed up Wget's Download Mechanism

**Brief Explanation:** This project requires the student to implement two different, but small features to GNU Wget which will eventually help in reducing the time taken for recursive downloads in Wget. The two features are:

1. if-modified-since Headers: Currently, when a file already exists on disk, Wget first sends a HTTP HEAD request and based on the response, sends a second HTTP GET request to the server. By parsing the "if-modified-since" header, this can be reduced to simply one GET request. A good starting point for this is RFC 7232 section 3.3.
2. TCP Fast Open: RFC 7413 describes a mechanism to reduce the number of Round Trips required to open a TCP Connection. This has been implemented in the Linux Networking Stack and since a large number of web servers are hosted on Linux systems, Wget may be able to get better performance during small file transfers or on connections with a high Round Trip Time.

**Expected Results:** At the end of the project, we should have support for the "if-modified-since" headers and TFO in Wget. Simultaneously, the relevant server side extensions need to be made to the test suite and tests written for the above features.

**Knowledge Prerequisites:** The student will have to be comfortable reading and understanding technical documentation and implementing them in C. A rudimentary knowledge of Python is desired but not mandatory. 
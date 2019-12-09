# Introduction
Initial Framework Downloader is based on Java Swing with monolithic thread. This software design brought many feedbacks in term of lengthy downloads due to queued process instead of parallel (multithread).

The purpose of Content Manager is to move to Java FX with multithread processing.

Second important issue to solve is the time spent on checkout 'ing the git repositories. Framework Downloader is using Eclipse JGit involving lot of very lengthy Java file operations.

Content Manager v1.0.0 will use same JGit Java library but implement the multithreaded process.

Content Manager v1.1.0 will see the use of a native network based service built upon libgit2. The UI will transfer the requests to this service and display the status.

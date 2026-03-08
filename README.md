# Java Jenkins Pipeline Demo

## Project Overview

      This project demonstrates how to run a basic Java program using a Jenkins pipeline.
      The Jenkins job is configured to pull the source code from a Git repository using the repository URL and then build and run the Java program automatically.
      
      The goal of this project is to understand the basics of Continuous Integration (CI) using Jenkins.

---

## Technologies Used

      * Java
      * Jenkins
      * Git
      * GitHub (or any Git repository)

---

## Project Structure

```
      java-jenkins-pipeline-demo
      │
      ├── src
      │   └── HelloWorld.java
      │
      ├── Jenkinsfile (optional if using pipeline script)
      └── README.md
```

---

## Java Program Example

      Example Java program used in this project:
      
      ```java
      public class HelloWorld {
          public static void main(String[] args) {
              System.out.println("Hello, Jenkins Pipeline!");
          }
      }
```

---

## Jenkins Pipeline Setup

      ### Step 1: Install Jenkins
      
      1. Install Jenkins on your system.
      2. Start the Jenkins server.
      3. Open Jenkins in your browser:

```
http://localhost:8080
```

---

      ### Step 2: Create a New Jenkins Job
      
      1. Open Jenkins Dashboard.
      2. Click **New Item**.
      3. Enter a project name.
      4. Select **Pipeline**.
      5. Click **OK**.

---

      ### Step 3: Configure Git Repository
      
      1. Scroll to **Pipeline** section.
      2. Choose **Pipeline script from SCM**.
      3. Select **Git**.
      4. Paste your **Repository URL**.

Example:

```
https://github.com/username/java-jenkins-pipeline-demo.git
```

---

      ### Step 4: Jenkins Pipeline Script (Example)
      
      ```groovy
      pipeline {
          agent any
      
          stages {
              stage('Clone Repository') {
                  steps {
                      git 'https://github.com/username/java-jenkins-pipeline-demo.git'
                  }
              }
      
              stage('Compile Java Program') {
                  steps {
                      sh 'javac src/HelloWorld.java'
                  }
              }
      
              stage('Run Java Program') {
                  steps {
                      sh 'java -cp src HelloWorld'
                  }
              }
          }
      }
```

---

## Running the Pipeline

      1. Go to Jenkins Dashboard.
      2. Open the pipeline job.
      3. Click **Build Now**.
      4. Jenkins will:
      
         * Clone the repository
         * Compile the Java program
         * Run the Java program

---

## Expected Output

```
    Hello, Jenkins Pipeline!
    ```

---

## Learning Outcome

      * Understand Jenkins pipeline basics
      * Connect Jenkins with a Git repository
      * Automate Java program build and execution
      * Learn Continuous Integration workflow

---



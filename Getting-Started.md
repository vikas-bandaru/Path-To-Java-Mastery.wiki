# Setting Up Java Development Environment on Windows 10/11

This guide provides step-by-step instructions on setting up your Java Development Environment for Java 8 on Windows 10 or Windows 11 operating systems.

## Step 1: Download Java JDK

1. Navigate to the [Oracle Java Archive](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html). Since Java 8 is older, it's listed in the archive section.
2. Choose the Java SE Development Kit 8uXXX version suitable for Windows. There will be options for both x86 (32-bit) and x64 (64-bit) systems. Select the one that matches your system architecture.
3. Accept the license agreement and download the installer.

## Step 2: Install Java JDK

1. Locate the downloaded installer and double-click to start the installation process.
2. Follow the on-screen instructions. Note the installation path (e.g., `C:\Program Files\Java\jdk1.8.0_xx`), as you will need it for setting the environment variables.

## Step 3: Set Environment Variables

1. Right-click on `This PC` or `My Computer` on your desktop or in File Explorer and select `Properties`.
2. Click on `Advanced system settings` on the left side.
3. In the System Properties window, go to the `Advanced` tab and click on `Environment Variables`.
4. Under `System Variables`, find and select the `Path` variable, then click on `Edit`.
   - If there is no `Path` variable, click `New` to create it.
5. In the Edit Environment Variable window, click `New` and add the path to the `bin` directory of your JDK installation (e.g., `C:\Program Files\Java\jdk1.8.0_xx\bin`).
6. Click `OK` to close each window.

## Step 4: Verify Installation

1. Open Command Prompt by typing `cmd` in the Start menu search bar and hitting Enter.
2. In the Command Prompt, type `java -version` and press Enter. You should see something like:
   ```
   java version "1.8.0_xx"
   Java(TM) SE Runtime Environment (build 1.8.0_xx-bxx)
   Java HotSpot(TM) 64-Bit Server VM (build 25.xx-bxx, mixed mode)
   ```
This output confirms that Java is successfully installed and accessible from the command line.

## Step 5: Install an IDE (Optional)

While you can develop Java applications using just a text editor and the command line, an Integrated Development Environment (IDE) can make your work much easier. Popular IDEs for Java include:

- [Eclipse](https://www.eclipse.org/downloads/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download/)
- [NetBeans](https://netbeans.apache.org/download/index.html)

Follow the installation instructions on the respective websites to install the IDE of your choice.

## Conclusion

You now have a basic Java development environment set up on your Windows 10/11 system, including the Java JDK and, optionally, an IDE. This environment will allow you to compile and run Java applications from the command line or within your IDE.

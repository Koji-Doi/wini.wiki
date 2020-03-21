# Environmental construction

WINI documents are to be converted to HTML5 in the end. At present, the only tool for that conversion is wini.pm, which I have created so far.

In other words, building a WINI environment means installing a text editor and wini.pm. However, a text editor should usually already have the bare minimum (such as a "notepad"). So, at its simplest, building the WINI environment is the installation of wini.pm.

The product wini.pm is published on github with MIT license. Anyone can download the archive for free and can use for profit or non-profit.

Perl interpreter is required to use WINI because wini.pm is a script written in Perl.

## Checking perl: Unix-like OS

Most so-called UNIX-like OS such as linux, FreeBSD and MacOS support Perl from the beginning. This makes the WINI super easy to set up. Just get a single file (wini.pm) and throw it into the appropriate directory. That's all it takes to use the WINI.

## Confirmation of Perl: MS-Windows

In the case of windows, it is necessary to install Perl first. 

You can look into NTSYS, ActivePerl, StrawberryPerl or Windows Subsystem for Linux (WSL).  Among these options, I would recommend the introduction of WSL. The Ubuntu distribution is probably the best. Even if you're not familiar with WINI or Perl, you'll still have a variety of useful text-processing tools at your fingertips, and they'll surely come in handy one day.

In this document, we will explain the procedure assuming that the windows user has chosen WSL. However, even if you choose NTSYS or any others, there should be no difference in the procedure after starting the command line, so don't worry.

# Getting wini.pm

The official distribution source of wini.pm is github.

First of all, download the zip file and extract it to an appropriate directory (folder). If you are familiar with GitHub system, do clone or whatever suitably. You should see wini.pm, test.wini and test.html in the extracted directory.

Let's go to the directory and type the following on the command line

```
perl wini.pm --version
```

See response message such as 'wini.pm Version 0 rel. 191213', and confirm the version number/release ID of wini.pm.

# start-up

From here, we will work on the command line.

First, launch the terminal and enable the console (if you've installed WSL and ubuntu on Windows, you'll see ubuntu in the menu, so click it).

Go to the directory where wini.pm was extracted and type the following on the command line

```
perl wini.pm --whole < test.wini > mytest.html
```

Hopefully, a new file called mytest.html will be created and its contents will be the same as the existing test.html. If you can confirm that, the configuration has been successful. Furthermore, you have already mastered how to create HTML files with wini.pm.

If you open test.html in your browser and test.wini in your editor, you will get a good idea of what the WINI system does.

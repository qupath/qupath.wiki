The previous section described how scripts can be used to automate analysis within QuPath, and apply it in a high-throughput manner across many images within a project.

In principle, scripts in this case aren't actually needed to get the final result - it would be possible to run all the commands for every image manually, and end up at the same place.  The benefit of scripting is that it makes the process a lot less manual, a lot faster, and a lot more reproducible - no longer undermined by a lapse in concentration leading to an error mouseclick.

However, this isn't the only purpose of scripting within QuPath.  Scripts can also be used to access far more features within QuPath, and to be able to customize the analysis in far greater ways to ensure that it answers the right questions.

This section describes a bit more of the technical background needed to make sense of QuPath's scripts.


### Why QuPath scripts are Groovy

The scripts produced by QuPath are created for a particular programming language: [Groovy](http://groovy-lang.org).  This was chosen because *Groovy* has a huge range of features, while closely matching the [Java](https://java.com/en/) programming language in which the majority of QuPath itself is written.  Programmers familiar with Java (or [similar](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages)) languages should have little trouble learning *Groovy* quickly, while someone new to programming can also pick it up due to its support for lots of shortcuts and user-friendly features.

Nevertheless, if someone *really* wants to use another language - perhaps *Javascript* or *Python*.

Technically, these questions may not have been asked very frequently.  QuPath has not been available for long, and indeed they may have been asked once or fewer.

Nevertheless, this page contains answers and links to answers.

### Is it possible to view the slide label?
Yes, see [this answer](https://github.com/qupath/qupath/issues/36#issuecomment-268772402).

### Why does QuPath recommend using US English region settings?
For consistency.  Lots of subtle and thorny issues can happen when representing numbers in different ways, in particular when switching between using dots or commas the decimal mark.

For example, ```1,001``` can either be a fairly large number or a small number depending upon where on the world it is read.

In some cases, QuPath has to use the 'dot' representation for decimals (e.g. when scripting), since this is Java's preferred form... and trying to work around this proved too difficult.  However, forcing everyone to use US English for everything (e.g. including exporting results) isn't a perfect solution, especially if other software (e.g. your preferred spreadsheet application) is set up to use something else.

Therefore QuPath does not (currently) insist on its preference for US English... but gives a warning to be **very** cautious about how numbers are represented and interpreted.

There is a more detailed technical description about the issues involved here [here](https://github.com/qupath/qupath/issues/29).

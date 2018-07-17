***Still to write... in the meantime, click image for YouTube video***

#### Analysis of Estrogen Receptor Tissue Microarray

There's no step-by-step guide here, although the video below shows the general process (from an older version of QuPath, so the screenshots may look a bit different).

The idea is to apply a similar workflow to that explained in detail for [[TMA CD3 analysis]], with a few differences:
* there's no need for tissue detection; we are interested in numbers of cells but not the area of tissue to calculate our final output (an H-score)
* rather than _Fast cell counts_, we instead rely on _Cell detection_ and subsequently training a classifier - the key details are in [[Detecting objects]] and [[Classifying objects]]

<a href="http://www.youtube.com/watch?feature=player_embedded&v=dIfoooAy-wM
" target="_blank"><img src="http://img.youtube.com/vi/dIfoooAy-wM/maxresdefault.jpg"
alt="Analysis of Estrogen Receptor Tissue Microarray" width="480" border="10" /></a>

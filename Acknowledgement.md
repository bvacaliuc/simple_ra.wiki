This project started following a conversation between Tom Hagen, VP of the [Society of Amateur Radio Astronomers (SARA)](http://radio-astronomy.org/) and Bogdan Vacaliuc at the [2016 SARA Western Conference](http://radio-astronomy.org/node/234) in Prescott, AZ.

Tom wanted everyone to be able to run Marcus Leech's [simple_ra](https://github.com/patchvonbraun/simple_ra/raw/master/simple_ra.doc) program as described in his paper, ["A 21cm Radio Telescope for the Cost-Conscious"](http://www.sbrac.org/files/budget_radio_telescope.pdf), but recognized that it was often very challenging to get everything installed and working given the fluid nature of Linux software and the many cascading dependencies between software versions.

[Corgan Labs](http://corganlabs.com/) had contributed a [GNURadio Live SDR Environment](https://gnuradio.org/redmine/projects/gnuradio/wiki/GNURadioLiveDVD) which eliminated these dependency issues and provided a stable set of programs pre-configured and working for many SDR receivers.  What was needed was to make 'simple_ra' work with this environment.

The effort to do this has led to this project.

Thanks so much to Tom Hagen, Marcus Leech and Corgan Labs for their contributions upon which this work could not have been possible.

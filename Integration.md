# Introduction
PhiBoard basically needs two things to work: some dashboard definitions and a smart home controller.

A dashboard description is a json file that specifies all the widgets that should be displayed, how the data to display should be retrieved and what actions can get performed.

As mentioned earlier PhiBoard does not attempt to communicate directly with you devices. Therefore you need a smart home hub as intermediator. This hub needs to be extended s.t it understands the commands sent by PhiBoard and delivers the data that should be displayed on it.
This is summary of final project for my Artificial Neural Networks course, which I took last semester. A few students (including me) were suggested to learn more about Long Short Term Memory networks and do a little research on them, as a final task. I got interested and decided to take up the challenge.

#Introduction
Long Short Term Memory (or LSTM) network is a type of Recurrent Neural Networks, where we introduce memory cell. Check out [this article](http://colah.github.io/posts/2015-08-Understanding-LSTMs/) for excellent and very illustrative introduction to LSTM. 

#Problem
I worked on adding problem (tackled [here](http://arxiv.org/pdf/1511.06464v2.pdf) or [here](http://papers.nips.cc/paper/1215-lstm-can-solve-hard-long-time-lag-problems.pdf)), where input is a sequence of pairs. First component is a real number from the interval [0, 1] and the second component is 0 or 1. Exactly two elements are marked with 1. Desired output is the sum of those elements marked with ones.

My research is based on code provided by my professor, Jan Chorowski.

#Goals
The ultimate goal would be getting rid of curriculum. A desire is to have a framework that we can use with problems where we cannot introduce curriculum learning.

I've made an attempt to achieve this as well as improve curriculum model.

#My experiments
When I understood how this particular architecture works I started tweaking with parameters to get the notion what is the response to them.

As suggested on the lecture by Lukasz Kaiser, in order to 'seal' gates I substituted sigmoid(x) with 1.2sigmoid(x) - 0.1. It turned out to be a major breakthrough. Such change boosted learning process so that it would finish in less than 20000 iterations. It seems that this 'sealing' improves generalization as well.

It turns out that it easier to train network not to return sum of two numbers but its projection on the interval [0,1]. In our case its just average of those two numbers to be added.
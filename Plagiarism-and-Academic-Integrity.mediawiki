__TOC__

== Plagiarism and Academic Integrity==
=== Objective ===
to understand giving proper credit, the Full disclosure Policy and know the resources to help avoid plagiarism.
Time estimated:  0.5hr; taken  0.5; date started:2020-01-12; date completed:2020-04-18 
== Progress ==
=== General Notes ===
;Notes From <ref>Ruth Isserlin Chapter 5 Plagiarism and academic integrity
 https://bcb420-2020.github.io/General_course_prep/plagiarism.html </ref>
:It is vital that you employ the full breath of knowledge that we have as a scientist and academic, but it is vital that you cite your sources and where you got this information from

:The Full disclosure policy for this course is “ If it’s not your own, new idea, it has a source. All sources must be referenced.”

: You can’t get credit for the same academic material twice which although a bit counter-intuitive since it's your own idea you must cite yourself

===Citation examples===
method from a publish article 

Iosilevskii G. Forward flight of birds revisited. Part 1: aerodynamics and performance. 2014;1(2):140248.
 citation based on<ref>National Library of Medicine Samples of Formatted References for Authors of Journal Articles
 https://www.nlm.nih.gov/bsd/uniform_requirements.html#journals </ref>

and paper from <ref>G. Iosilevskii Forward flight of birds revisited. Part 1: aerodynamics and performance
 https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4448904/ </ref>


Code
<div class="toccolours mw-collapsible mw-collapsed" style="width:800px">
Python
<div class="mw-collapsible-content">
<source lang=“Python”>

import numpy as np
from matplotlib import pyplot as plt
from matplotlib import animation

# First set up the figure, the axis, and the plot element we want to animate
fig = plt.figure()
ax = plt.axes(xlim=(0, 2), ylim=(-2, 2))
line, = ax.plot([], [], lw=2)

# initialization function: plot the background of each frame
def init():
    line.set_data([], [])
    return line,

# animation function.  This is called sequentially
def animate(i):
    x = np.linspace(0, 2, 1000)
    y = np.sin(2 * np.pi * (x - 0.01 * i))
    line.set_data(x, y)
    return line,

# call the animator.  blit=True means only re-draw the parts that have changed.
anim = animation.FuncAnimation(fig, animate, init_func=init,
           frames=200, interval=20, blit=True)

plt.show()

#jiminy_crist  2013
</source>
 </div>
 </div>

:Author:jiminy_crist
:URL:[https://stackoverflow.com/questions/16132798/python-animation-graph/16133279 Python animation graph [closed]
]<ref>jiminy_crist Python animation graph [closed]
 https://stackoverflow.com/questions/16132798/python-animation-graph/16133279 </ref>




“Multiple inputs do not mean there are multiple parameters but mean there are many values for one parameter that have been inputted to function at once time. While in Python, we need a for loop to iteratively call a function to process the inputs.” (Fanxing Bu 2020) <ref>Fanxing Bu Fanxing's Insights!
 https://github.com/bcb420-2020/student_LoadingBFX/wiki/Insights </ref>



== Conclusion and outlook ==
*In BCH441 we did a similar chapter to this; however, we can’t get credit for the same thing twice so I had to write this all over again!

*Its important to cite your sources so that you can give proper credit, one day I may be cited too!

== Notes and References ==
<references /> 
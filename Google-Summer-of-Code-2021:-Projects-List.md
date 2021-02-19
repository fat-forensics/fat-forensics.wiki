# Google Summer of Code (GSoC) 2021 -- Ideas List #

## Useful Information ##

Before choosing a project from the *project list* or proposing your own
project, please have a look at the [Development Roadmap] of
FAT Forensics.
Browsing through our GitHub *[issues]* and *[pull requests]* is also a good
idea.
If as part of your application you wish to develop a prototype of a certain
feature or submit a pull request, please read our [Developers Guide].
In particular, you should take a note of our [Code Formatting] instructions,
which will help you to adhere to our coding style.
If you want to discuss a project with us, please reach out on the dedicated
[GSoC room on gitter].
We look forward to receiving your applications!

## Projects ##

One of the FAT Forensics' goals is to provide *modular implementations* of
relevant functionality alongside a high-level API targeted at the end-users.
If you propose to implement a particular tool or technique, please give some
thought to its implementation design, focusing on independent algorithmic
components that could be reused for other implementations.
For example, a *surrogate explainer* can be composed from *data augmenter*,
*interpretable representation* and *local model*; this modular approach is
described in the [build LIME yourself] *How-to Guide*.

> **Skills and Experience**
>
> All of the projects will require you to write Python code, document it
  -- using reStructured Text (reST) -- and write appropriate unit and
  integration tests (PyTest).
  Additionally, background in *Machine Learning*, *Artificial Intelligence* or
  *Data Science* will be helpful.
  Knowledge of algorithmic *fairness*, *accountability* and *transparency*
  is a plus, however not required.

### Project 1: Feature Importance and Influence ###

| | |
|----------------------|----------------------------------|
| **Title**            | Feature Importance and Influence |
| **Tag**              | Transparency                     |
| **Difficulty**       | Medium                           |
| **Priority**         | High                             |
| **Extra Technology** | N/A                              |
| **Mentor**           | Alex Hepburn                     |

> **Motivation**
>
> Working on this project you will implement various algorithms to help the
  user better understand how a black-box predictive model, e.g., a machine
  learning algorithm, is influenced by features in the training data.
  This set of tools will help to debug and explain opaque models,
  hence engender confidence in their usage and deployment.

There are two types of feature influence and importance that need to be
considered: global and local.
The first one reflects how features influence the behaviour of the model as a
whole; the latter indicates how features contribute to a prediction of a
particular data point.
Throughout the project you will investigate these techniques and implement them
within FAT Forensics.
Some of them are listed in the [Development Roadmap]; others are
discussed in blog posts such as [this one][kaggle].
A successful project will conclude in merging tested and documented code into
upstream and writing a relevant *User Guide* and/or *How-to Guide*.

If you're familiar with the topic and want to drive this project an extra mile,
you can consider implementing alternative transparency tools that also use
features as the explanations, but in a different way.
For example, [ANCHORS] indicate which features should be kept fixed to maintain
the current prediction given by a black-box model.

### Project 2: Influential Data Points ###

| | |
|----------------------|-------------------------------------------------|
| **Title**            | Influential Data Points                         |
| **Tag**              | Transparency                                    |
| **Difficulty**       | Hard                                            |
| **Priority**         | High                                            |
| **Extra Technology** | Python's `multiprocessing`, Cython (optional)   |
| **Mentor**           | Kacper Sokol                                    |

> **Motivation**
>
> Working on this project you will implement various algorithms aimed at
  explaining *predictions* of black-box models using exemplars, i.e., relevant
  data points.
  These techniques are particularly useful for audience who is
  not familiar with Machine Learning concepts, therefore requires
  "explanations by example".

With this project we hope to implement exemplar-based explanations for
predictions of black-box Machine Learning models.
Ideally, some of these tools would be *model-agnostic* -- applicable to any
predictive model -- however model-specific approaches -- designated for a
particular model class, e.g., decision trees -- could be a good start and
constitute a base of a successful project.
Such techniques can be found under different names, e.g.,
[influential examples], [prototypes and criticisms] or
[influence functions].
[ProtoDash and contrastive explanations] -- also described in
[this paper][1711.00399] -- may be considered as well.

Since some of these techniques may require significant computation, a savvy
student may decide to parallelise the code or optimise it with Cython.
This demanding task can either be woven into the original plan or executed
once the core deliverable of the project has been achieved.

### Project 3: Measuring and Mitigating Unfairness ###

| | |
|----------------------|-------------------------------------|
| **Title**            | Measuring and Mitigating Unfairness |
| **Tag**              | Fairness                            |
| **Difficulty**       | Easy/Medium                         |
| **Priority**         | Medium                              |
| **Extra Technology** | N/A                                 |
| **Mentor**           | Raul Santos-Rodriguez               |

> **Motivation**
>
> Predictive models often come with unintended biases that can lead to
  discrimination of groups and individuals underrepresented in the training
  data set, e.g., for historical reasons.
  Working on this project you will implement a pipeline for detecting,
  measuring and mitigating unfair behaviour of machine learning models.

This project will require you to discover the fast-paced landscape of fairness
in predictive modeling and implement state-of-the-art techniques for detecting,
measuring and mitigating algorithmic bias.
A successful project will have implemented a proof-of-concept pipeline
consisting of at least one algorithm for each of these tasks.
A [fairness and machine learning] book may be a useful background reading
material if you are new to these concepts and perusing the source code of the
[AI Fairness 360 software] package may be a good technical introduction.

### Project 4: Classifier Calibration for Reliable Probabilities ###

| | |
|----------------------|---------------------------------------------------|
| **Title**            | Classifier Calibration for Reliable Probabilities |
| **Tag**              | Accountability                                    |
| **Difficulty**       | Hard                                              |
| **Priority**         | Low                                               |
| **Extra Technology** | N/A                                               |
| **Mentor**           | Peter Flach                                       |

> **Motivation**
>
> Probabilistic predictive models often output uncalibrated predictions --
  the estimated probability does not reflect the probability of the
  underlying event.
  Such behaviour leads to over- or under-confident predictions, which may harm
  the users' trust in the system.
  While working on this project you will implement state-of-the-art
  calibration techniques that can "fix" output of such classifiers,
  engendering trust in their usage.

In this project you will implement state-of-the-art calibration techniques as
part of FAT Forensics *accountability* module.
While [scikit-learn takes care of basic calibration algorithms], these are far
from the bleeding edge.
Novel approaches such as [beta calibration], [distribution calibration] or
[Dirichlet calibration] tend to perform better.
A successful project would implement *at least one* of these techniques as a
model-agnostic tool.

## Application Template ##

When planning your project please make sure that you take into consideration
the time needed for code review and merging your contributions into upstream.
Writing code documentation, tests and its appropriate formatting should be
done alongside the code development and the work plan should reflect that.
A *complete* but small contribution is valued more than a lot of functionality
without tests and documentation since the latter cannot be merged without
additional work.

As a part of your final report summarising your work during GSoC, we will ask
you to write a *How-to Guide(s)* for the feature(s) that you developed.
As a reference you may want to have a look at one of the existing guides:
[build LIME yourself].

---

**Personal details**
1. full name
1. email address
1. internet communicators IDs
1. GitHub ID
1. mother tongue
1. country from which you will be working (inc. time zone)
1. university name, course details & graduation date
1. number of submitted GSoC applications and the priority this proposal

**Questions to answer in your proposal**
- Are you proposing your own project or applying for an existing one?
- Why do you want to work with us and why did you choose this particular project?
- How does the project relate to your self and professional development goals, and fit into your education and career plans?
- Are you regularly contributing to open source (indicate projects)?
- Have you participated in GSoC before; what was the organisation/project, the results and where to find them?
- What is your background in Artificial Intelligence, Machine Learning, algorithmic Fairness/Accountability/Transparency and Python programming (or any other relevant skills and experience)?
- Have you opened an issue or submitted a pull request for FAT Forensics (provide GitHub links)?
- Do you plan holidays or have any commitments over the summer?

In your proposal present the **details** of your project supported by an outline of the envisaged **timeline/work plan** for **each week** of the GSoC programme.

> **Note**
>
> We will prioritise students who engaged with our organisation, e.g., submitted pull requests, proposed improvements, identified bugs or opened issues. We will also give preference to applicants who will benefit the most from working with us.

[Development Roadmap]: https://fat-forensics.org/roadmap.html
[issues]: https://github.com/fat-forensics/fat-forensics/issues
[pull requests]: https://github.com/fat-forensics/fat-forensics/pulls
[Developers Guide]: https://fat-forensics.org/development.html
[Code Formatting]: https://fat-forensics.org/development.html#code-formatting
[GSoC room on gitter]: https://gitter.im/fat-forensics/GSoC
[build LIME yourself]: https://fat-forensics.org/how_to/transparency/tabular-surrogates.html
[kaggle]: https://www.kaggle.com/learn/machine-learning-explainability
[ANCHORS]: https://www.aaai.org/ocs/index.php/AAAI/AAAI18/paper/view/16982
[influential examples]: https://christophm.github.io/interpretable-ml-book/influential.html
[prototypes and criticisms]: https://christophm.github.io/interpretable-ml-book/proto.html
[influence functions]: https://arxiv.org/abs/1703.04730
[ProtoDash and contrastive explanations]: https://github.com/IBM/AIX360#local-post-hoc-explanation
[1711.00399]: https://arxiv.org/abs/1711.00399
[fairness and machine learning]: https://fairmlbook.org/
[AI Fairness 360 software]: https://github.com/IBM/AIF360
[scikit-learn takes care of basic calibration algorithms]: https://scikit-learn.org/stable/modules/calibration.html
[beta calibration]: http://proceedings.mlr.press/v54/kull17a.html
[distribution calibration]: https://icml.cc/Conferences/2019/ScheduleMultitrack?event=4873
[Dirichlet calibration]: https://papers.nips.cc/paper/9397-beyond-temperature-scaling-obtaining-well-calibrated-multi-class-probabilities-with-dirichlet-calibration
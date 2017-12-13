So now that we have a handle on graphically representing data, let's get started with our first analysis technique. The technique is called Naive Bayes, and it is used heavily in natural language and text processing. With this strategy we can analyze the frequency of words to solve problems.

# Sensitivity vs Specificity

Bayes rule revolves around two main terms: sensitivity and specificity. Sensitivity measures the amount of true positives in a population, while specificity measures the amount of true negatives in a population.
Imagine going to the doctor and getting tested for strep throat. If the test comes back positive, and you really have strep throat, then you would be placed in the true positive group. Therefore, you would contribute to a rise in the sensitivity.

Likewise, if you went to the doctor and the test results were negative, (and do not have strep throat in actuality), then you would be placed in the true negative group. This also means that you would contribute to a rise in the specificity.

In the image above, we have Positive Predictive Value (PPV) and Negative Predictive Value (NPV).

PPV = TruePositive / (TruePositive + FalsePositive)

NPV = TrueNegative / (TrueNegative + FalseNegative)

Depending on the situation, it may be more beneficial to focus on maximizing the accuracy of one over the other; however this is not always the case. For a moment, consider optimizing cancer tests. What would be the best strategy?
Would it be good to maximize sensitivity in cancer tests (leaving specificity to suffer)? Probably not. If patients are diagnosed with cancer (without actually having it), then this would mean that patients without cancer would be receiving chemotherapy treatments. On the same note, it wouldn't be a good idea to maximize specificity because this would mean that people with cancer have a greater chance of not being diagnosed.

# Naive Bayes

Naive Bayes is an approach for classifying data based on frequency. Suppose you enjoy reading about the latest technology, and you subscribe to the Apple and Microsoft blogs. You would probably expect "ipad", "mobile", and "iphone" in an Apple post, while Microsoft would have "windows", and "surface". So if a trained classifier was given "Macs are awesome", it would most likely return "Apple".

A simple coding example to demonstrate the power of Naive Bayes uses the sklearn library. Here we will see how the computer associates "Coffee is the best".

The necessary classes for doing Naive Bayes are CountVectorizer and GaussianNB. If you browse the documentation a little bit, you may notice that there are much more complicated algorithms that could yield better results. The usage for these other algorithms are basically the same.

# Conclusion

The Naive Bayes approach is a useful algorithm to have in your toolbox for [machine learning](https://github.com/deepakkumar1984/SiaNet). Remember, Naive Bayes is called "naive" because it does not consider word order when processing data -- allowing us to achieve a quicker performance time. One drawback for this algorithm is that it does not consider sentence context very well.

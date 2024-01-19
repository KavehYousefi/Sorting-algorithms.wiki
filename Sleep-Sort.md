<strong>Sleep sort</strong> constitutes a ludibund, potentially impractical, sorting algorithm based upon the delay of each input sequence element's collation by an amount of time units commensurate to the subject's value or intended location in the sorted destination.

<h1>Origin</h1>
<p>
  The sleep sort algorithm originated in a <i>4chan</i> forum post by an anonymous user, issued on January 20th, 2011, at 12:22 o'clock, and formulated as a bash script. Extracted, approximately in an <i>ipsissima verba</i> fashion, bar its formatting, the initial communication comprised the following:[4chan2011geniussleepsort]
</p>

```
Genius sorting algorithm: Sleep sort

1 Name: Anonymous 2011-01-20 12:22
Man, am I a genius. Check out this sorting algorithm I just invented.

#!/bin/bash
function f() {
    sleep "$1"
    echo "$1"
}
while [ -n "$1" ]
do
    f "$1" &
    shift
done
wait

example usage:
./sleepsort.bash 5 3 6 3 6 3 1 4 7
```

<p>
  The paravaunt significance's apportionment appertains to the function <code>f</code>, an operative unit dedicated to each of the input sequence's element's sorting by application of a twissel of steps:
</p>
<ul>
  <li>The <code>sleep</code> function is invoked in order to prorogate the current element's sorting by a number of seconds tantamount to its value.</li>
  <li>The actual sorting is accompassed by the element's issuing to the standard output, which in this particular program emulates a rearranged sequence's state.</li>
</ul>
<p>
  The ampersand <code>&amp;</code> option orders a process' execution in the background, capacitating an asynchronous mode of operation which permits other commands to proceed without hindrances; its provision constituting a remedy for an immediate forking mechanism's lacuna in the language — namely, the abstinence from explicit threading in bash.
</p>


<h1>Foundational Concepts</h1>
<p>
  In its most basic nature, the sleep sort algorithm produces for any element of the input sequence a thread, delays the same's execution by a number of time units equal to the element's value, and, upon its reactivation, transfers the element to the destination. It wones in the prorogation action that the correct arrangement is accomplished.
</p>

<h2>Formal Definition</h2>
<p>
  A rather informal species of elucidation shall adhibit an aperçu concerning the procedure's nature, ere augmented stringency in the formulation is supplied in a piece of pseudocode:
</p>

<p>Given</p>
<ul>
  <li>the input sequence to sort, <i>inputSequence</i>,</li>
  <li>the, at its inchoate state empty, sequence to collect the sorted elements, <i>sortedSequence</i>,</li>
  <li>and an initially empty set of threads, <i>sortingThreads</i>,</li>
</ul>
<p>the following applies:</p>
<ol>
  <li>Generate for each element <i>e</i> of the input sequence <i>inputSequence</i> a new thread <i>t</i> which, upon its its invocation, inserts <i>e</i> at the rear of the <i>outputSequence</i>.</li>
  <li>Delay, or <i>sleep</i>, the thread <i>t</i> for a number of time units equal to the value of <i>e</i>.</li>
  <li>Insert <i>t</i> at any position into the <i>sortingThreads</i>.</li>
  <li>Start each thread in the <i>sortingThreads</i>.</li>
  <li>Wait until each thread in the <i>sortingThreads</i> has completed its operation.</li>
</ol>
<p>Ensuing from these stages, the <i>outputSequence</i> should comprehend the sorted elements of the <i>inputSequence</i>.</p>

<p>A formulation of the algorithm as a function from an input sequence, which comprehends the unsorted non-negative real numbers, to their sorted equivalents in a new collection, shall be adduced in the following:</p>

<pre>
function sleepSort (inputSequence : non-negative real[0..*])
  let sortedSequence ← empty sorted sequence of non-negative real numbers
  let sortingThreads ← empty set of threads
  
  { Generate for each element in the inputSequence a thread and store }
  { it in the sortingThreads.                                         }
  for each element in inputSequence do
    { Each element's thread, when started, waits a number of       }
    { time units tantamount to the element's value, ere adding the }
    { element to the sortingThreads.                               }
    let elementThread ← make thread
                          sleep (element)
                          append element to tail of sortedSequence
                        end thread
    
    sortingThreads ← sortingThreads ∪ elementThread
  end for
  
  { Start the sortingThreads in an approximate parallel fashion. }
  for thread in sortingThreads do
    start thread
  end for
  
  { Ensure all sortingThreads' completion by joining the same. }
  for thread in sortingThreads do
    join thread
  end for
  
  return sortedSequence
end function
</pre>

The following <i>Unified Modeling Language</i> (UML) sequence diagram shall serve in a coarse visual explication of sleep sort's principles:

![Sleep-sort_sequence-diagram](https://github.com/KavehYousefi/Sorting-algorithms/assets/12713784/d10f01aa-67d8-4de3-922c-90f68725ad14)


<h2>Implementation</h2>
<p>
  A requisitum to the asynchronous operative principle that impels the algorithm, an implementing programming language ought to accommodate some warklume for parallel executions, or a sufficiently potent approximation thereof upon the veridical means' lacuna. The original bash script, by its standard not endowed with more sophisticated implements, resorted to background processes; while most programming languages, either as a consequence of their inherent dation, or as a contingent of advenient libraries, will most likely resort to threads.
</p>
<p>
An exemplary implementation in Common Lisp shall follow, the same requires the <i>Quicklisp</i> library manager [beane2015quicklispbeta] and the <i>Bordeaux-Threads</i> library [ionescu2016bordeauxthreads] in order to provide the multithreading capabilities tharfed by the algorithm:
</p>

```cl
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Import of libraries and definition of package.               -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(ql:quickload 'bordeaux-threads)

;;; -------------------------------------------------------

(defpackage :sleep-sort
  (:import-from :bordeaux-threads
                #:join-thread
                #:make-thread
                #:thread)
  (:use :cl))

(in-package :sleep-sort)



;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Declaration of types.                                        -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(deftype list-of (&optional (element-type '*))
  "The ``list-of'' type defines a list composed of zero or more
   elements, each member of which conforms to the ELEMENT-TYPE,
   defaulting to the generic sentinel ``*''."
  (let ((predicate (gensym)))
    (declare (type symbol predicate))
    (setf (symbol-function predicate)
      #'(lambda (candidate)
          (declare (type T candidate))
          (and
            (listp candidate)
            (loop
              for    element of-type T in (the list candidate)
              always (typep element element-type)))))
    `(satisfies ,predicate)))

;;; -------------------------------------------------------

(deftype sequence-of (&optional (element-type '*))
  "The ``sequence-of'' type defines a sequence composed of zero or more
   elements, each member of which conforms to the ELEMENT-TYPE,
   defaulting to the generic sentinel ``*''."
  (let ((predicate (gensym)))
    (declare (type symbol predicate))
    (setf (symbol-function predicate)
      #'(lambda (candidate)
          (declare (type T candidate))
          (and
            (typep candidate 'sequence)
            (every
              #'(lambda (element)
                  (declare (type T element))
                  (typep element element-type))
              (the sequence candidate)))))
    `(satisfies ,predicate)))

;;; -------------------------------------------------------

(deftype non-negative-number ()
  "The ``non-negative-number'' type defines a real-valued number greater
   than or equal to zero (0), and thus capable of being an argument to
   the Common Lisp ``sleep'' function."
  '(real 0 *))

;;; -------------------------------------------------------

(deftype numeric-sequence ()
  "The ``numeric-sequence'' type defines a sequence composed of zero or
   more non-negative real numbers."
  '(sequence-of non-negative-number))

;;; -------------------------------------------------------

(deftype numeric-vector ()
  "The ``numeric-vector'' type defines a vector composed of zero or more
   non-negative real numbers."
  '(vector non-negative-number *))

;;; -------------------------------------------------------

(deftype thread-list ()
  "The ``thread-list'' type defines a list composed of zero or more
   ``thread'' objects."
  '(list-of bt:thread))



;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Implementation of sleep sort.                                -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defun prepare-thread-for-element (element output-sequence)
  "Creates a new thread for the ELEMENT which comprehends a resting, or
   \"sleep\", of a tally of seconds equal to the ELEMENT's value, and
   its subsequent insertion at the OUTPUT-SEQUENCE's tail, and returns
   the thus generated thread instance."
  (declare (type non-negative-number element))
  (declare (type numeric-vector      output-sequence))
  (the bt:thread
    (bt:make-thread
      #'(lambda ()
          (sleep element)
          (vector-push element output-sequence)
          (values)))))

;;; -------------------------------------------------------

(defun generate-sorting-threads (sequence-to-sort output-sequence)
  "Generates for each element in the SEQUENCE-TO-SORT a thread
   responsible for its \"sleep\" and consecutive insertion into the
   OUTPUT-SEQUENCE, and returns these threads in a list."
  (declare (type numeric-sequence sequence-to-sort))
  (declare (type numeric-vector   output-sequence))
  (the thread-list
    (map 'list
      #'(lambda (element)
          (declare (type non-negative-number element))
          (the bt:thread
            (prepare-thread-for-element element output-sequence)))
      sequence-to-sort)))

;;; -------------------------------------------------------

(defun sleep-sort (sequence-to-sort)
  "Sorts the SEQUENCE-TO-SORT according to the \"sleep sort\" algorithm
   and returns a vector comprehending its rearranged elements."
  (declare (type numeric-sequence sequence-to-sort))
  (let* ((output-sequence (make-array
                            (length sequence-to-sort)
                            :element-type    'non-negative-number
                            :initial-element 0
                            :adjustable      NIL
                            :fill-pointer    0))
         (sorting-threads (generate-sorting-threads sequence-to-sort
                                                    output-sequence)))
    (declare (type numeric-vector output-sequence))
    (declare (type thread-list    sorting-threads))
    
    ;; Ensure all SORTING-THREADS' completion by waiting for their
    ;; termination.
    (dolist (sorting-thread sorting-threads)
      (declare (type bt:thread sorting-thread))
      (bt:join-thread sorting-thread))
    
    (the numeric-vector output-sequence)))
```

<h2>Time Complexity</h2>
<p>
  The measurement of sleep sort's performance in terms of temporal impositions constitutes an exercise encumbered with several convolutions, accruing to the points explicated in the preceding section its dioristic respondency to the processed data items' own forms, that is, the input elements as qualities in addition to their quantitative assessment. In its foundational principle, sleep sort relays the intricateness woning in the input sequence elements' correct arrangement to the efforts of the implementing programming language and its host infrastructure, in particular the operating system's task scheduler, by whose mediation a kenspeckle mete of opacity is introduced into the analysis.
</p>
<p>
  As is the wont with common supputations of the <i>big O</i> metric, the handling of objects proceeds in a Procrustean manner: each such member is considered an atomic entity of equipollent contribution to its peers. A raminification of this avenue in consideration, the quantity as a paravaunt and exclusive property participates in the $O$ reckoning.
</p>

<h3>Implementation-Independent Reckoning</h3>
<p>
  A conspection upon the desiderated metric destitute of the host system's affluence redes to approach an imputation of
  $$O(\max(input))$$
  for an input sequence $input$, a supputation aware of the largest element's delay as the effective upper threshold for a processing's conclusion.[tuckfield2021dive]
</p>

<h3>Implementation-Dependent Reckoning</h3>
<p>
  Sleep sort's haecceity inflicts a congenital infraction to this system: Not only the quantity, but the elements as values themselves ought to be adhibited attention during the $O$ calculation process, and, as an advenient factor, the responsible system's thread scheduler.
</p>
<p>
  Belwariar [belwariar2023sleepsort] proposes a time complexity of
  $$O(N \log(N) + \max(input))$$
  for an input sequence $input$ with a tally of $N$ elements, where $\max(input)$ designates the largest member.
</p>
<p>
  The solution derives from two distinct provenances: Imprimis, the thread castaldy is naturally relayed to the operating system's (OS) scheduling component, the priority queue, its most common crebritude in expected performance, begotten by its induction of all $input$ elements, resolves to $O(N \log(N))$.
</p>
<p>
  Its second moeity, $O(\max(input))$, emanates from the resting threads, the same are awoken in a sequence commensurate to each element's represented duration; the largest among which, denoted as $\text{max}(input)$, produces the worst case.
</p>
<p>
  The two constituents' champarty produces sleep sort's estimated complexity:
  $$O(sleepSort) = O(insertionTime) + O(maximumDelayTime) = O(N \log(N) + \max(input))$$
</p>


<h1>Assessment</h1>
Sleep sort's properties, in particular its performance and its frailties, have been the subject of preponderantly informal online disquisitions [stackoverflow2011q6474318], [quora2012whatissleepsort], [reddit2020_4chansleepsort], albeit recent literature commits in sparse occasions to this wike.[tuckfield2021dive]

<h2>Dependencies</h2>
The algorithm's exact behavior constitutes a dependency upon several aspects:
<ul>
  <li>The programming language's delay facility.</li>
  <li>The timer reliability.</li>
  <li>The operating system's priority queue.</li>
</ul>

A further elaboration's dation shall attend with enhanced sophistication to the material.

<strong>The programming language's delay facility:</strong> The underlying language's prorogation mechanism in its foundational nature, that is, the presence as well as the granularity, influence the sorting behest's actual timing. QBasic's <code>sleep</code> statement, as a forbisen, admits merely integral values as specifiers for seconds, whereas Java accommodates a range of milliseconds through nanoseconds mediated by the same type when utilizing the method <code>Thread.sleep(…)</code>; bash and Common Lisp extend the cognominant operation's range into floating-point precision, which subsumes the contingency for fractions of seconds, protruding into the milliseconds realm.

<strong>The timer reliability:</strong> A second facette of the temporal facility, independent of its granular conformation, relates to the timing device's accuracy in its sampling. Even if, theoretically, vouching for milliseconds or nanoseconds in its clock's subdivision, the scheduling may still deviate from a punctual delivery. This means, as an example, that a thread homologated to schedule for activation after 500 milliseconds may not actually be triggered at such pace, but rather, say, just after 510 milliseconds — depending on the system's intrinsics, capabilities, and current state.

<strong>The operating system's priority queue:</strong> An ultimate bailiwick accorded to the operating system, the management of threads or processes in the desinent instance relays to the infrastructure's tier endowed with the competence of a responsible priority queue. A user on the platform <i>reddit</i> [reddit2020_4chansleepsort], an example being adduced, reports that the Linux scheduler's temporal performance has degraded from $O(1)$ to $O(\log(N))$ in more recent versions.



<h2>Advantages</h2>
As delivered to any witness' conspectuity, sleep sort's operation principle subscribes to a very simplistic approach that barters most explicitness in computational efforts to the bailiwick of the programming language's, and ultimately, the host system's thread scheduler.

<h2>Disadvantages</h2>
<p>
  Sleep sort's eath conformation offers an agathokakological facette, a woning to both its fortitude and its hamartia. The latter aspect derives from the implications that target its elements and its infrastructure.[tuckfield2021dive] 
</p>

<h3>Incompatibility with Negative Numbers</h3>
<p>
  The most conspicable, and aiblins most peisant, frailty accommodated its commorancy in the algorithm pertains to the incapability to process, in its verbatim state, negative numbers, as delays are exclusively sensible for non-negative numbers from the integral or floating-point range.
</p>

<h3>Dependency upon Software and Hardware Capabilities</h3>
<p>
  A prerequisite of sleep sort's capacitation is only satisfied if the software or hardware provide the concurrency implements for simulating a rest and resumption for activities. Such competences' absence from any of these substrates most likely render the algorithm a thing of impossibility.
</p>

<h3>Weak Determinism and Correctness Guarantee</h3>
<p>
  The result's correctness resides under the purview of the thread scheduling component — a factor usually beyond the influence of the application programmer, and, <i>a fortiori</i>, eloigned from veridical predictability, as the scheduler, which holds in particular for elements compressed into intimiate vicinage by their values, is homologated to modulate its threads' execution or be rather cavalier with the principles of patration in concurrency. Such deportment may exchange the thread order and, as a consectary, the sorting arrangement in the output sink.
</p>

<h3>Idiosyncratic Runtime Complexity</h3>
<p>
  Sleep sort's lacuna in regards to its time complexity's determinism, the $O$ metric, issues in a great mete from a dependency upon the input elements' numeric values, rather than their quantity, a fact whose governance by its own proprium operates withershins to the basic principles of common runtime computations that eschew the individual constituent's identity.
</p>
<p>
  As an example adduced, a sequence of 1000 elements in the closed interval from inclusive zero (0) to inclusive two (2) intended for sorting is entalented with a far superior celerity in its processing than a singleton list of the element with the value 1000, as the former may delay their insertion's entirety by a maximum of two (2) seconds, while the latter appropriates a duration of 1000 seconds.
</p>
<p>
  The overall sorting process' duration constitutes in its ultimity a variable on the upper extremum among the input sequence's members, forecause the largest element dictates by its imposed delay the termination point. The worst case, hence, involves a tantamount of the greatest object to sort.
</p>  


<h1>Practical Utilization</h1>
The pecularities commorant in sleep sort, nearly perforce, ostend to vitiate its eligibility for pragmatic purposes; however, a daimen set of instances serve to alleviate its status as a pure mateotechny.

<h2>Waiting Time for Autonomous Robots</h2>
<p>Tatabe et al. [tatebe2014movctrlrssi] avail themselves with the sleep sort algorithm as one of two possible warklumes for the determination of a machine's waiting time in their endeavor to maintain a network of autonomous robots. These agents engage in the pursuit of an ad-hoc network's castaldy by immediate intercourse and the usance of the <i>received signal strength indicator</i> (RSSI) metric. A treble of states, namely <i>waiting</i>, <i>moving</i>, and <i>reference</i>, among which the incipient behavior assumes the default circumstance, appertain at any moment to their definition. In order to transition from the waiting to the mobile state, an individually apportioned time span, the waiting time, is supputated, following one of two avenues: either a random number restricted to a specific range, or the sleep sort technique; the latter's relative stability and celerity has been the subject of plaudit by the authors.</p>

<p>The same group of researchers, augmented by further participants, refers to sleep sort — contingently in a diminished role — in a subsequent project committed to <i>wireless mesh networks</i> (WMN) [tatebe2016effectdeploywmn], harnessing a twissel of <i>sleep sort coefficient</i>s.</p>

<h2>Workload Assignment in Web Servers</h2>
<p>The technique's beneficial attributes have experienced their incorporation in a circumstance imbued with elevated pertinence to pragmatism in the year 2020 by the <i>Puma</i> project, a web server implemented as a coefficiency of the Ruby programming language and the <i>Rack</i> web server interface, in its fifth rendition. The sleep sort algorithm's administration, pursued as a <i>ballon d'essai</i> contemporaneous to the release, intersperses points of heeding to the web socket by sorting the workers by ascending degree of their current workload: The “sleep” duration grows in commensuration with the busyness factor.[berkopec2020pumafaster]</p>

<h2>A Warklume for Nortelry</h2>
<p>The kenspeckle reliance of sleep sort upon concurrent implements and its concomitant simplicity in conceptual and manifest aspects embues the algorithm with the conspicable tenability of the potential for a medium in communicating to interested parties the foundational notions of concurrency, in particular, but without coercive impositions, threads as concrete actors in this field.</p>
<p>Such a parhedral employment's pursuit has been proposed by [altcademy2023sleepsort] as a hypothetical use case, and has been attested in practice by Bhayani [bhayani2023understandconc] in a personal account during his engagement with the <i>Go</i> programming language.</p>
<p>A less gracious docimasy applied to sleep sort as a putative <i>raison d'être</i> relates to its deterring features, the alliciency of which, commorant in a meretricious proposal for eath construe and incorporation, beget a <i>kairos</i> for ruminations about the embuing vantages and inflicting frailties during a quesited fitten sorting technique's selection.[altcademy2023sleepsort]</p>


<h1>Further References</h1>
<p>Maugre its existency's relative adumbration, sleep sort's involvement in parhedral social and popular areas may still be attested.</p>

<p>A humorously limned card game desumes a parcel of its diorism, concomitant to its agnomination, from the sorting algorithm, claiming its participants' occupation to involve a personal metronomy, as the playing of a person's card shall concur in a tempestive manner during the game.[floorpi2020sleepsort]</p>


<h1>Related Subjects</h1>
<p>This more recent algorithm should not be confounded with a nearly cognominant sorting program, <i>sleepsort</i>, discovered by Jonathan Traugott and presented in the year 1989, the same derives from a perquisition of <i>merge sort</i>.[traugott1989deductive]</p>


<h1>Acknowledgments</h1>
<p>
  The UML diagrams have been created by adminiculum of the software <i>Microsoft Visio®</i>, augmented in its potential by Pavel Hruby's stencils and templates package.[hruby2013visiouml]
</p>


<h1>Bibliography</h1>
<p>
  <div>[4chan2011geniussleepsort]</div>
  <div>The 4chan contributors, <i>Genius sorting algorithm: Sleep sort</i>, archive of post from Junary 20th, 2011</div>
  <div><a href="https://archive.fo/xhGo" target="_blank">https://archive.fo/xhGo</a></div>
  <div>Notes:
    <ul>
      <li>Archive of the 4chan post which originally presented the sleep sort algorithm.</li>
    </ul>
  </div>
</p>

<p>
  <div>[altcademy2023sleepsort]</div>
  <div>The Altcademy Team, <i>Sleep Sort (not practical, but an interesting concept)</i>, June 15th, 2023</div>
  <div><a href="https://www.altcademy.com/blog/sleep-sort-not-practical-but-an-interesting-concept/" target="_blank">https://www.altcademy.com/blog/sleep-sort-not-practical-but-an-interesting-concept/</a></div>
  <div>Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Produces an implementation in the Python programming language.</li>
      <li>Adduces a contingent real-world scenario: a project which gathers data from multiple sensors whose recorded data ought to be arranged in ascending order for the purpose of analyzing trends in the measurement.</li>
    <ul>
  </div>
</p>

<p>
  <div>[angadi2023sleepsort]</div>
  <div>Lakshmi Angadi, <i>Sleep Sort</i>, accessed on November 18th, 2023</div>
  <div><a href="https://iq.opengenus.org/sleep-sort/" target="_blank">https://iq.opengenus.org/sleep-sort/</a></div>
  <div>Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Defines sleep sort as a “time-based sorting technique”.</li>
      <li>Produces a pseudocode formulation.</li>
      <li>Produces an implementation in the Java programming language.</li>
      <li>Proffers an assumption regarding the time complexity.</li>
      <li>Enumerates several disadvantages.</li>
    </ul>
  </div>
</p>

<p>
  <div>[beane2015quicklispbeta]</div>
  <div>Zach Beane, <i>Quicklisp beta</i>, April 30th, 2015<div>
  <div><a href="https://www.quicklisp.org/beta/" target="_blank">https://www.quicklisp.org/beta/</a></div>
  <div>Notes:
    <ul>
      <li>Presents the Quicklisp library manager for Common Lisp.</li>
    </ul>
  </div>
</p>

<p>
  <div>[belwariar2023sleepsort]</div>
  <div>Rachit Belwariar, <i>Sleep Sort – The King of Laziness / Sorting while Sleeping</i>, November 16th, 2023</div>
  <div><a href="https://www.geeksforgeeks.org/sleep-sort-king-laziness-sorting-sleeping/" target="_blank">https://www.geeksforgeeks.org/sleep-sort-king-laziness-sorting-sleeping/</a></div>
  <div>Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Provides implementations in the programming languages C, C#, Java, and Python 3.</li>
      <li>Proffers an assumption regarding the time complexity:
        <ul>
          <li>
            Assumes an overall time complexity of
              <div>$O(N \log(N) + \max(input))$,</div>
            where
            <ul>
              <li>$input$ — the input array</li>
              <li>$N$ — number of elements in the $input$ array.</li>
            </ul>
          </li>
          <li>This is founded upon several points:
            <ul>
              <li>
                <div>
                  The creation of multiple threads is realized by the operating
                  system's intrinsics, utilizing a priority queue for its
                  scheduling purposes.
                </div>
                <div>
                  ⇒ The insertion of all elements into this queue
                     imposes the estimate of $O(N\log(N))$.
                </div>
              </li>
              <li>
                <div>
                  The output's obtention is completed following all threads'
                  patration, that is, their "awakenings". Given a random access
                  sequence <i>threads</i> comprehending the elements' threads, it
                  requires <i>O(threads[i])</i> to wake the <i>i</i>-th array element's thread.
                </div>
                <div>
                  ⇒ Hence it will take a maximum of $O(\max(input))$ for
                     the largest element's thread to awake.
                </div>
              </li>
            </ul>
          </li>
        </ul>
      </li>
     <li>Enumerates several disadvantages.</li>
    </ul>
  </div>
<p>

<p>
  <div>[berkopec2020pumafaster]</div>
  <div>Nate Berkopec, <i>We Made Puma Faster With Sleep Sort</i>, September 17th, 2020</div>
  <div><a href="https://www.speedshop.co/2020/09/17/we-made-puma-faster-with-sleep-sort.html" target="_blank">https://www.speedshop.co/2020/09/17/we-made-puma-faster-with-sleep-sort.html</a></div>
  <div>
    Notes:
    <ul>
      <li>Describes one of the experimental performance features of <i>Puma 5</i>, a Ruby/Rack web server built for parallelism, nevened <code>wait_for_less_busy_worker</code>, the same utilizes a variation of the sleep sort in order to diminish latency through the insertion of modest prorogation to the listening on a worker's socket.</li>
    </ul>
  </div>
</p>

<p>
  <div>[bhayani2023understandconc]</div>
  <div>Arpit Bhayani, <i>Understanding concurrency in Golang using a the sleepsort algorithm</i>, 2023</div>
  <div><a href="https://arpitbhayani.me/blogs/sleepsort-golang/" target="_blank">https://arpitbhayani.me/blogs/sleepsort-golang/</a></div>
  <div>
    Notes:
    <ul>
      <li>Utilizes sleep sort as a vehicle for instructing oneself in the subject of concurrency in the Go programming language context.</li>
      <li>Utilizes Go routines and the <code>WaitGroup</code> type.</li>
      <li>A <code>WaitGroup</code> maintains a collection of <i>goroutines</i> and abides until their conjoint conclusion.</li>
      <li>A <i>goroutine</i> establishes a lightweight thread of execution, the castaldy of which constitutes the Go runtime's bailiwick.</li>
    </ul>
  </div>
</p>

<p>
  <div>[bl0ckeduser2020geniussortalg]</div>
  <div>The 4chan contributors, <i>Genius sorting algorithm: Sleep sort</i>, 31st December, 2020
  <div><a href="https://web.archive.org/web/20151231221001/http://bl0ckeduser.github.io/sleepsort/sleep_sort_trimmed.html" target="_blank">https://web.archive.org/web/20151231221001/http://bl0ckeduser.github.io/sleepsort/sleep_sort_trimmed.html</a></div>
  <div>Notes:
    <ul>
      <li>Partial archive of the 4chan post which originally presented the sleep sort algorithm.</li>
    </ul>
  </div>
</p>

<p>
  <div>[christian2016algorithms]</div>
  <div>Brian Christian, Tom Griffiths, <i>Algorithms to Live By: The Computer Science of Human Decisions</i> (2016), page 282; ISBN-13: 9781627790376; ISBN-10: 1627790373, date of publication: April 19th, 2016; published by Henry Holt and Company</div>
  <div>
    Notes:
    <ul>
      <li>Touches the subject of sleep sort in a quick and cursory manner.</li>
      <li>Subsumes the algorithm into a “beyond-comparison sorting theory”, as the input items are not directly juxtaposed.</li>
      <li>Mentions the subterfuge exercised by the algorithm in its claim of efficacy and feasibility.</li>
      <li>Reckons the dependency upon the input items' size, rather than their tally, as “intoxicating”.</li>
    </ul>
  </div>
</p>

<div>[floorpi2020sleepsort]</div>
<div>The floorpi wiki contributors, <i>Sleep Sort - Floor Pi Wiki</i>, October 26th, 2020</div>
<div><a href="https://thirdwest.scripts.mit.edu/~thirdwest/wiki/index.php?title=Sleep_Sort" target="_blank">https://thirdwest.scripts.mit.edu/~thirdwest/wiki/index.php?title=Sleep_Sort</a></div>
<div>
  Notes:
  <ul>
    <li>Describes a humorous card game whose pursuit is claimed to be occupied with the realization of the sleep sort algorithm, as the participants employ their retentive facilities as an instrinic metronome during the playing of their cards at the correct time.</li>
  </ul>
</div>

<p>
  <div>[fukamachi2011sleepsortcl]</div>
  <div>Eitarow Fukamachi, <i>Modern Common Lisp</i>, July 19th, 2011</div>
  <div><a href="http://modern-cl.blogspot.com/" target="_blank">http://modern-cl.blogspot.com/</a></div>
  <div>Notes:
    <ul>
      <li>Demonstrates an implementation of sleep sort in Common Lisp.</li>
    </ul>
  </div>
</p>

<p>
  <div>[hruby2013visiouml]</div>
  <div>Pavel Hruby, <i>Visio Stencil and Template for UML 2.5</i>, December 27th, 2013</div>
  <div><a href="http://softwarestencils.com/uml/index.html" target="_blank">http://softwarestencils.com/uml/index.html</a></div>
  <div>
    Notes:
    <ul>
      <li>Offers the software <i>Visio stencils for UML and SysML</i>, containing UML stencils and templates for Microsoft Visio.</li>
    </ul>
  </div>
</p>

<p>
  <div>[ionescu2016bordeauxthreads]</div>
  <div>Stelian Ionescu, <i>Bordeaux Threads project</i>, May 21st, 2016</div>
  <div><a href="https://bordeaux-threads.common-lisp.dev/" target="_blank">https://bordeaux-threads.common-lisp.dev/</a></div>
  <div>Notes:
    <ul>
      <li>Describes the Common Lisp concurrency library <i>Bordeaux Threads</i>.</li>
    </ul>
  </div>
</p>

<p>
  <div>[non2020sleepsortalg]</div>
  <div>Dmitry Non, <i>Sleep sort algorithm</i>, in <i>Weird Programming</i>, July 2nd, 2020</div>
  <div><a href="https://weird-programming.dev/algorithms/sleep-sort.html" target="_blank">https://weird-programming.dev/algorithms/sleep-sort.html</a></div>
  <div>
    Notes:
    <ul>
      <li>Furnishes an enumerated stepwise description of sleep sort.</li>
      <li>Demonstrates implementations in the programming languages Clojure, Go, and Ruby.</li>
      <li>Treats of the performance and usability aspects.</li>
      <li>Proposes solutions to common problems, namely, multiplication factors and an extension to negative numbers by a dedicated data structure's adminiculum.</li>
    </ul>
  </div>
</p>

<p>
  <div>[quora2012whatissleepsort]</div>
  <div>The Quora contributors, <i>What is sleep sort?</i>, 2012; accessed on November 17th, 2023</div>
  <div><a href="https://www.quora.com/What-is-sleep-sort" target="_blank">https://www.quora.com/What-is-sleep-sort</a></div>
  <div>Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Mentions its provenance.</li>
      <li>Presents a pseudocode formulation:
<pre>
  procedure printNumber(n) 
    sleep n seconds 
    print n 
  end 
  &nbsp;
  for arg in args 
    run printNumber(arg) in background 
  end 
  wait for all processes to finish
</pre>
      </li>
      <li>Discusses enhancements of the algorithm.</li>
    </ul>
  </div>
</p>

<p>
  <div>[reddit2020_4chansleepsort]</div>
  <div>The reddit contributors, <i>4chan: Sleep sort</i>, 2020; accessed on November 17th, 2023</div>
  <div><a href="https://www.reddit.com/r/programming/comments/i0dcx/comment/c1zulkl/" target="_blank">https://www.reddit.com/r/programming/comments/i0dcx/comment/c1zulkl/</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the sleep sort algorithm.</li>
      <li>
        Mentions the introduction of assumptions on the runtime of
        the operating system's process scheduler.
      </li>
      <li>
        <div>Adduces the conjecture that the sleep sort algorithm fails if any
        of the numbers is smaller than the amount of time requisite for the
        original list's processing.</div>
        <div>As an example: if a million numbers had to be sorted, with the
        first being equal to 2, the last equaling 1, the printing of 2
        would precede the other elements' output.</div>
      </li>
      <li>Mentions that the current Linux scheduler (at the time of the writing)
        ostends a scheduling time of $O(logN)$, whereas the older scheduler,
        in the versions less than or equal to 2.6.22, exhibited $O(1)$.</li>
      <li>One user's suggestion for an enhancement:
        <ol>
          <li>Determine the input list's length, $N$.</li>
          <li>
            <div>For each element $list[i]$ at position $i$:</div>
            <div>&nbsp;&nbsp;sleep $(list[i] + n - i)$ ticks.</div>
          </li>
        </ol>
      </li>
    </ul>
  </div>
</p>

<p>
  <div>[rosettacode2023sleepsort]</div>
  <div>The Rosetta Code contributors, <i>Sorting algorithms/Sleep sort</i>, July 8th, 2023</div>
  <div><a href="https://rosettacode.org/wiki/Sorting_algorithms/Sleep_sort" target="_blank">https://rosettacode.org/wiki/Sorting_algorithms/Sleep_sort</a></div>
  <div>Notes:
    <ul>
      <li>Presents implementations of the sleep sort algorithm in a variety of programming languages.</li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2008q200469]</div>
  <div>
    The Stack Overflow contributors,
    <i>What is the difference between a process and a thread?</i>,
    October 14th, 2008
  </div>
  <div><a href="https://stackoverflow.com/questions/200469/what-is-the-difference-between-a-process-and-a-thread" target="_blank">https://stackoverflow.com/questions/200469/what-is-the-difference-between-a-process-and-a-thread</a></div>
  <div>Notes:
    <ul>
      <li>Elucidates the discrepancies atwixt processes and threads.</li>
      <li>
        In a compendious diction:
        <ul>
          <li>
            Process:
            <ul>
              <li>Provides the resources requisite to a program's execution.</li>
              <li>Owns
                <ul>
                  <li>a virtual address space,</li>
                  <li>executable code,</li>
                  <li>open handles to system objects,</li>
                  <li>a security context,</li>
                  <li>a unique process identifier,</li>
                  <li>environment variables,</li>
                  <li>a priority class,</li>
                  <li>minimum and maximum working set sizes,</li>
                  <li>and at least one thread of execution.</li>
                </ul>
              </li>
              <li>Each process commences with a single thread, often called the "primary thread".</li>
              <li>Additional threads can be created by a process' threads.</li>
            </ul>
          </li>
          <li>Thread:
            <ul>
              <li>An entity within a process.</li>
              <li>Can be scheduled for execution.</li>
              <li>All threads of a process share its virtual address space and system resources.</li>
              <li>Additionally, each thread maintains
                <ul>
                  <li>exception handlers,</li>
                  <li>a scheduling priority,</li>
                  <li>thread local storage,</li>
                  <li>a unique thread identifier,</li>
                  <li>and a set of structures used by the system to save
                  the thread context until it is scheduled.</li>
                </ul>
              </li>
            </ul>
          </li>
        </ul>
      </li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2009q1455695]</div>
  <div>The Stack Overflow contributors, <i>Forking / Multi-Threaded Processes | Bash</i>, September 21st, 2009</div>
  <div><a href="https://stackoverflow.com/questions/1455695/forking-multi-threaded-processes-bash" target="_blank">https://stackoverflow.com/questions/1455695/forking-multi-threaded-processes-bash</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the forking of processes in bash, realized via the <code>&</code> option.</li>
    </ul>
  </div>
</p>

<div>[stackoverflow2010q21082]</div>
<div>The Stack Overflow contributors, <i>What is the most obscure sorting algorithm you know? [closed]</i>, November 24th, 2010</div>
<div><a href="https://softwareengineering.stackexchange.com/questions/21082/what-is-the-most-obscure-sorting-algorithm-you-know" target="_blank">https://softwareengineering.stackexchange.com/questions/21082/what-is-the-most-obscure-sorting-algorithm-you-know</a></div>
<div>
  Notes:
  <ul>
    <li>Mentions sleep sort as a, at the time of its answer's posting, novel sorting algorithm of the obscure ilk.</li>
  </ul>
</div>

<p>
  <div>[stackoverflow2011q6156541]</div>
  <div>The Stack Overflow contributors, <i>Threads in bash?</i>, May 27th, 2011</div>
  <div><a href="https://stackoverflow.com/questions/6156541/threads-in-bash" target="_blank">https://stackoverflow.com/questions/6156541/threads-in-bash</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the utilization of threads in bash scripts.</li>
      <li>Mentions that bash does not support threading per se.</li>
      <li>Instead, one may launch multiple processed in the background.</li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2011q6474318]</div>
  <div>The Stack Overflow contributors, <i>What is the time complexity of the sleep sort?</i>, June 24th, 2011</div>
  <div><a href="https://stackoverflow.com/questions/6474318/what-is-the-time-complexity-of-the-sleep-sort">https://stackoverflow.com/questions/6474318/what-is-the-time-complexity-of-the-sleep-sort</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the time complexity of the sleep sort algorithm.</li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2012q10475599]
  <div>The Stack Overflow contributors, <i>What does -n mean in Bash?</i> May 7th, 2012</div>
  <div><a href="https://stackoverflow.com/questions/10475599/what-does-n-mean-in-bash" target="_blank">https://stackoverflow.com/questions/10475599/what-does-n-mean-in-bash</a></div>
  <div>Notes:
    <ul>
      <li>Describes the <code>-n</code> argument or string operator in a bash script.</li>
      <li>The same serves to test whether a string or variable is not empty.</li>
      <li>This operator is frequently employed in conditionals (<code>[ ... ]</code>)
          for ascertaining an execution if or iteration while a certain test
          subject is not the empty string.</li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2017q163748]</div>
  <div>The Stack Overflow contributors, <i>How to do "Sleep sort" for negative numbers as well? [closed]</i>, May 19th, 2017</div>
  <div><a href="https://codereview.stackexchange.com/questions/163748/how-to-do-sleep-sort-for-negative-numbers-as-well" target="_blank">https://codereview.stackexchange.com/questions/163748/how-to-do-sleep-sort-for-negative-numbers-as-well</a></div>
  <div>
    Notes:
    <ul>
      <li>Discusses contingencies for the extension of sleep sort's capabilities to include negative numbers.</li>
      <li>Redes the detection of the minimum element from the input sequence and its utilization as an offset for the sleeping routine.</li>
    </ul>
  </div>
</p>

<p>
  <div>[stackoverflow2020q59601665]<div>
  <div>The Stack Overflow contributors, <i>Trying to fork a process in bash script</i>, January 5th, 2020</div>
  <div><a href="https://stackoverflow.com/questions/59601665/trying-to-fork-a-process-in-bash-script" target="_blank">https://stackoverflow.com/questions/59601665/trying-to-fork-a-process-in-bash-script</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the forking of processes in bash, realized via the <code>&</code> option.</li>
      <li>Mentions that an immediate “fork” command is not available in bash.</li>
      <li>Instead, its effect can be simulated via <code>&</code>.</li>
  </div>
</p>

<p>
  <div>[tatebe2014movctrlrssi]</div>
  <div>Naoki Tatebe, Toshinori Kagawa, Kiyohiko Hattori, <i>自律ロボット群の通信電波強度を均等化する移動制御法 (Movement control method to equalize RSSI of autonomous robots)</i> (Japanese), 2014</div>
  <div><a href="https://www.jstage.jst.go.jp/article/jsmermd/2014/0/2014__2A2-X02_1/_pdf" target="_blank">https://www.jstage.jst.go.jp/article/jsmermd/2014/0/2014__2A2-X02_1/_pdf</a></div>
  <div>Notes:
    <ul>
      <li>Please note that the text, for my personal, comprehension has been translated from its Japanese original to an English language variant by adminiculum of the <i>Google Translate</i> online service, located under <a href="https://translate.google.com/" target="_blank">https://translate.google.com/</a>.</li>
      <li>Translated title and subtitle: <i>Movement control method to equalize RSSI of autonomous robots</i>.</li>
      <li>Demonstrates a newly developed algorithm for the generation of ad-hoc networks that employs a mickle quantity of small autonomous robots, the same avail themselves with immediate communication and the <i>received signal strength indicator</i> (RSSI) metric in order to maintain the appropriated distances among each other.</li>
      <li>At any instant, a disjunct set of states may be assumed by a robot: <i>standby</i>, <i>moving</i>, or <i>reference</i>.</li>
      <li>At its inchoation, each robot resides in the standby state.</li>
      <li>All waiting robots determine an individual suspension time based on a random value, ensuing from whose passage the moving state is instigated.</li>
      <li>Two methods are proposed for the waiting time reckoning, one being a random method whose random numbers obey to a specified range; the other employs sleep sort.</li>
      <li>
        As an alternative to ranged random numbers, the formula (labeled as Equation (1))
          $$T_{n} = x * (N_{n} * a + b)$$
        in conjunction with sleep sort is utilized to determine the waiting time $T_{n}$ after which an abiding robot is rendered a mobile agent.
      </li>
      <li>
        It is stated that the sleep sort method, while not the fastest solution, provides relative stability and yet fast results.
      </li>
      <li>The results obtained by the sleep sort variant are supputated as commendable.</li>
    </ul>
  </div>
</p>

<p>
  <div>[tatebe2016effectdeploywmn]</div>
  <div>Naoki Tatebe, Kiyohiko Hattori, Toshinori Kagawa, Yasunori Owada, Kiyoshi Hamaguchi, Keiki Takadama, <i>受信電波強度を用いた効率的な自律ロボット群展開制御による無線通信網構築—災害時の障害を抽象化した行動不能率による検証— (Effective Deployment of Wireless Mesh Network Using Mobile Robots Based on RSSI —Performance Evaluation from the View Point of Movement Impossibility Rate—)</i> (Japanese), 2016</div>
  <div><a href="https://www.jstage.jst.go.jp/article/sicetr/52/3/52_160/_pdf" target="_blank">https://www.jstage.jst.go.jp/article/sicetr/52/3/52_160/_pdf</a></div>
  <div>Notes:
    <ul>
      <li>Please note that the text, for my personal, comprehension has been translated from its Japanese original to an English language variant by adminiculum of the <i>Google Translate</i> online service, located under <a href="https://translate.google.com/" target="_blank">https://translate.google.com/</a>.</li>
      <li>Demonstrates a newly developed deployment method of <i>wireless mesh network</i> (WMN).</li>
      <li>Utilizes a group of mobile robots, their accoutrements entailing a wireless transceiver.</li>
      <li>Radio signal strength indicators (RSSI) are used to deploy the WMN.</li>
      <li>Mentions the sleep sort algorithm in the context of <i>sleep sort coefficients</i>.</li>
    </ul>
  </div>
</p>

<p>
  <div>[traugott1989deductive]</div>
  <div>Jonathan Traugott, <i>Deductive Synthesis of Sorting Programs</i>, 1989</div>
  <div><a href="https://www.sciencedirect.com/science/article/pii/S0747717189800409/pdfft?md5=959b89ae2eafa3cf4b49e31aa7c668d4&pid=1-s2.0-S0747717189800409-main.pdf" target="_blank">https://www.sciencedirect.com/science/article/pii/S0747717189800409/pdfft?md5=959b89ae2eafa3cf4b49e31aa7c668d4&pid=1-s2.0-S0747717189800409-main.pdf</a></div>
  <div>
    Notes:
    <ul>
      <li>Discusses several sorting algorithms.</li>
      <li>Describes, on the pages 565 and 566, an algorithm norned <i>sleepsort</i>, which, however, does not partake of an identity with the nearly cognominant <i>sleep sort</i> concept adduced by an anonymous user of the 4chan imageboard in 2011.</li>
      <li>The <i>sleepsort</i> program in this source constitutes a discovery by a purposeful tracing of a branch in the <i>mergesort</i> derivation.</li>
    </ul>
  </div>
</p>

<p>
  <div>[tuckfield2021dive]</div>
  <div>
    Bradford Tuckfield,
    <i>Dive Into Algorithms: A Pythonic Adventure for the Intrepid Beginner</i>, 2021; “Chapter 4: Sorting and Searching”, pages 70–72;
    published by <i>No Starch Press</i>
  </div>
  <div>
    Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Demonstrates an implementation in the Python programming language.</li>
      <li>Mentions the dioristic dependency of the algorithm of the size of its elements </li>
      <li>Estimates a runtime performance of $O(\max(list))$ for an input sequence $list$.</li>
      <li>Enumerates several disadvantages:
        <ul>
          <li>Cannot sort sequences comprehending negative numbers.</li>
          <li>Execution depends on outliers: for example, an input sequence length of 1000 elements conditions a minimum runtime of 1000 seconds.</li>
          <li>Elements whose values are in a close vicinage may be inserted in the wrong order if a perfect concurrency in the thread execution does not transpire.</li>
          <li>The presence and quality of the threading capabilities depend upon the executing system's hardware and software.</li>
          <li>The runtime performance, or <i>big O</i>, constitutes an unreliable factor because of the influence of the elements to sort as values.</li>
        </ul>
      </li>
      <li>Enumerates its dioristic nature and it representing “a fascinating new generation of algorithms”, the same are “native to computers”.</li>
    </ul>
  </div>
</p>

<p>
  <div>[w3resource2023javasleepsort]</div>
  <div>The w3resource contributors, <i>Java: Sleep Sort Algorithm</i>, March 1st, 2023
  <div><a href="https://www.w3resource.com/java-exercises/sorting/java-sorting-algorithm-exercise-17.php" target="_blank">https://www.w3resource.com/java-exercises/sorting/java-sorting-algorithm-exercise-17.php</a></div>
  <div>
    Notes:
    <ul>
      <li>Furnishes an implementation of sleep sort in the Java programming language.</li>
      <li>Supplements a flowchart illustration of the program's workings.</li>
    </ul>
  </div>
</p>

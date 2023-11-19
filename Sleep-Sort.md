<strong>Sleep sort</strong> constitutes a ludibund, potentially impractical, sorting algorithm based upon the delay of each input sequence element's collation by an amount of time units commensurate to the subject's value or intended location in the sorted destination.

<h1>Origin</h1>
<p>
  The sleep sort algorithm originated in a <i>4chan</i> forum post by an anonymous user, issued on January 20th, 2011, at 12:22 o'clock, and formulated as a bash script. Extracted, approximately in an ipsissima verba fashion, bar its formatting, the initial communication comprised the following:[4chan2011geniussleepsort]
</p>
<pre>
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
</pre>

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
  A rather informal species elucidation shall adhibit an aperçu concerning the procedure's nature, ere augmented stringency in the formulation is supplied in a piece of pseudocode:
</p>

<p>Given</p>
<ul>
  <li>the input sequence to sort, <i>inputSequence</i>,</li>
  <li>the, at its inchoate state empty, sequence to collect the sorted elements, <i>sortedSequence</i>,</li>
  <li>and an initially empty set of threads, <i>sortingThreads</i>,</li>
</ul>
<p>the following holds:</p>
<ul>
  <li>Generate for each element <i>e</i> of the input sequence <i>inputSequence</i> a new thread <i>t</i> which, upon its its invocation, inserts <i>e</i> at the rear of the <i>outputSequence</i>.</li>
  <li>Delay, or <i>sleep</i>, the thread <i>t</i> for a number of time units equal to the value of <i>e</i>.</li>
  <li>Insert <i>t</i> at any position into the <i>sortingThreads</i>.</li>
  <li>Start each thread in the <i>sortingThreads</i>.</li>
  <li>Wait until each thread in the <i>sortingThreads</i> has completed its operation.</li>
</ul>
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
  
  { Ensure all sortingThreads' complection by joining the same. }
  for thread in sortingThreads do
    join thread
  end for
  
  return sortedSequence
end function
</pre>


<h2>Implementation</h2>
<p>
  A requisitum to the asynchronous operative principle that impels the algorithm, an implementing programming language ought to accommodate some warklume for parallel executions, or a sufficiently potent approximation thereof upon the veridical means' lacuna. The original bash script, by its standard not endowed with more sophisticated implements, resorted to background processes; while most programming languages, either as a consequence of their inherent dation, or as a contingent of advenient libraries, will most likely resort to threads.
</p>
<p>
An exemplary implementation in Common Lisp shall follow, the same requires the <i>Bordeaux-Threads</i> library [ionescu2016bordeauxthreads] in order to provide the multithreading capabilities tharfed by the algorithm:
</p>
<pre>
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Import of libraries and definition of package.               -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(ql:quickload 'bordeaux-threads)

;;; -------------------------------------------------------

(defpackage :sleep-sort
  (:use
    :cl
    :bordeaux-threads))

(in-package :sleep-sort)



;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Declaration of types.                                        -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(deftype non-negative-number ()
  "The ``non-negative-number'' type defines a real-valued number greater
   than or equal to zero (0), and thus capable of being an argument to
   the Common Lisp ``sleep'' function."
  '(real 0 *))

;;; -------------------------------------------------------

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

(deftype numeric-list ()
  "The ``numeric-list'' type defines a list composed of zero or more
   non-negative real numbers."
  '(list-of non-negative-number))

;;; -------------------------------------------------------

(deftype thread-list ()
  "The ``thread-list'' type defines a list composed of zero or more
   ``thread'' objects."
  '(list-of bt:thread))

;;; -------------------------------------------------------

(deftype numeric-vector ()
  "The ``numeric-vector'' type defines a vector composed of zero or more
   non-negative real numbers."
  '(vector non-negative-number *))



;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
;; -- Implementation of sleep sort.                                -- ;;
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;

(defun prepare-thread-for-element (element output-sequence)
  "Creates a new thread for the ELEMENT which comprehends a resting, or
   \"sleep\" of a tally of seconds equal to the ELEMENT's value, and its
   subsequent insertion at the OUTPUT-SEQUENCE's tail, and thus
   generated thread instance."
  (declare (type non-negative-number element))
  (declare (type numeric-vector      output-sequence))
  (the bt:thread
    (bt:make-thread
      #'(lambda ()
          (sleep element)
          (vector-push-extend element output-sequence)
          (values)))))

;;; -------------------------------------------------------

(defun generate-sorting-threads (sequence-to-sort output-sequence)
  "Generates for each element in the SEQUENCE-TO-SORT a thread
   responsible for its \"sleep\" and consecutive insertion into the
   OUTPUT-SEQUENCE, and returns these threads in a list."
  (declare (type numeric-list   sequence-to-sort))
  (declare (type numeric-vector output-sequence))
  (the thread-list
    (loop
      for     element of-type non-negative-number in sequence-to-sort
      collect (prepare-thread-for-element element output-sequence))))

;;; -------------------------------------------------------

(defun sleep-sort (sequence-to-sort)
  "Sorts the SEQUENCE-TO-SORT according to the \"sleep sort\" algorithm
   and returns a vector comprehending its rearranged elements."
  (declare (type numeric-list sequence-to-sort))
  (let* ((output-sequence (make-array 0
                            :element-type    'non-negative-number
                            :initial-element 0
                            :adjustable      T
                            :fill-pointer    0))
         (sorting-threads (generate-sorting-threads sequence-to-sort
                                                    output-sequence)))
    (declare (type numeric-vector output-sequence))
    (declare (type thread-list    sorting-threads))
    
    ;; Ensure all SORTING-THREADS' completing by waiting for their
    ;; termination.
    (dolist (sorting-thread sorting-threads)
      (declare (type bt:thread sorting-thread))
      (bt:join-thread sorting-thread))
    
    (the numeric-vector output-sequence)))
</pre>


<h1>Generalization</h1>
<p>
  The restriction to elements from the set of real values, or an even more stringent subdivision pandering to the implementation host's delay routine's argument type, may be mitigated by a form of indirection that accords to every element intended for sorting a compatible surrogate desumed from the admissible sleeping operation's type.
</p>
<p>
  If, an example being adduced, a sequence of strings shall be sorted in an ascending mode by their character count, any among these tallies produces a non-negative integral value, and by mediation of which data type, in most programming languages homologated in its nature for immediate application to the delay invocation, already an apropos delegate.
</p>
<p>
  Transcriptions subsumed into this conceptual species experience their employment, among other circumstances, in hashing functions and the comparison of arbitrary objects, such as endorsed by the Java <code>Comparator</code> interface.
</p>

<p>
  The following pseudocode shall procure a variation on the already defines basic algorithm, extended by a function, <code>getElementDelay (element : any)</code>, which for an element of any type returns a delay in the appropriate time unit commensurable to the input's “size”.
</p>
<pre>
{ Reckons and returns a numeric delay for the input element. }
function getElementDelay (element : any)
  { Implementation and returning of a numeric value conformant with }
  { the sleep function for the element argument.                    }
end function
&nbsp;
function sleepSort (inputSequence : any[0..*])
  let sortedSequence ← empty sorted sequence of any objects
  let sortingThreads ← empty set of threads
  { Generate for each element in the inputSequence a thread and store }
  { it in the sortingThreads.                                         }
  for each element in inputSequence do
    { Each element's thread, when started, waits a number of       }
    { time units tantamount to the element's value, ere adding the }
    { element to the sortingThreads.                               }
    let elementThread ← make thread
                          let delay ← getElementDelay (element)
                          sleep (delay)
                          append element to tail of sortedSequence
                        end thread
    &nbsp;
    sortingThreads ← sortingThreads ∪ elementThread
  end for
  &nbsp;
  { Start the sortingThreads in an approximate parallel fashion. }
  for thread in sortingThreads do
    start thread
  end for
  &nbsp;
  { Ensure all sortingThreads' complection by joining the same. }
  for thread in sortingThreads do
    join thread
  end for
  &nbsp;
  return sortedSequence
end function
</pre>


<h1>Assessment</h1>
Sleep sort's properties, in particular its performance and its frailties, have been the subject of chiefly informal online disquisitions ([stackoverflow2011q6474318], [quora2012whatissleepsort], [reddit2020_4chansleepsort]).

<h2>Dependencies</h2>
The algorithm's exact behavior constitutes a dependency upon several aspects:
<ol>
  <li><strong>The programming language's delay facility:</strong> The underlying language's prorogation mechanism in its foundational nature, that is, the presence as well as the granularity, influence the sorting behest's actual timing. QBasic's <code>sleep</code> statement, as a forbisen, admits merely integral values as specifiers for seconds, whereas Java accommodates a range of milliseconds through nanoseconds mediated by the same type; bash and Common Lisp extend the cognominant operation's range into floating-point precision, which subsumes the contingency for fractions of seconds, protruding into the milliseconds realm.</li>
  
  <li><strong>Timer reliability:</strong> A second facette of the temporal facility, independent of its granular conformation, relates to the timing device's accuracy in its sampling. Even if, theoretically, vouching for milliseconds or nanoseconds in its clock's subdivision, the scheduling may still deviate from a punctual delivery. This means, as an example, that a thread homologated to schedule for activation after 500 milliseconds may not actually be triggered at such pace, but rather, say, just after 510 milliseconds — depending on the system's intrinsics, capabilities, and current state.</li>
  
  <li><strong>The priority queue:</strong> An ultimate bailiwick accorded to the operating system, the management of threads or processes in the desinent instance relays to the infrastructure's tier endowed with the competence of a responsible priority queue. A user on the platform <i>reddit</i> ([reddit2020_4chansleepsort]), an example being adduced, reports that the Linux scheduler's temporal performance has degraded from O(1) to O(logN) in more recent versions.</li>
</ol>

<h2>Time Complexity</h2>
<p>
  The measurement of sleep sort's performance in terms of temporal impositions constitutes an exercise encumbered with several convolutions, accruing to the points explicated in the preceding section its dioristic respondency to the processed data items' own forms.
</p>
<p>
  As is the wont with common supputations of the <i>big O</i> metric, the handling of objects proceeds in a Procrustean manner: each such member is considered an atomic entity of equipollent contribution to its peers. A raminification of this avenue in consideration, the quantity as a paravaunt and exclusive property participates in the <i>O</i> reckoning.
</p>
<p>
  Sleep sort's haecceity inflicts a congenital infraction to this system: Not only the quantity, but the elements as values themselves ought to be adhibited attention during the <i>O</i> calculation process.
</p>
<p>
  Belwariar ([belwariar2023sleepsort]) proposes a time complexity of
  <div><i>O(N log(N) + max(input))</i></div>
  for an input sequence <i>input</i> with a tally of <i>N</i> elements, where <i>max(input)</i> designates the largest element.
</p>
<p>
  The solution derives from two distinct provenances: Imprimis, the thread castaldy is naturally relayed to the operating system's (OS) scheduling component, the priority queue, its most common crebritude in expected performance, begotten by its induction of all <i>input</i> elements, resolves to <i>O(N log(N))</i>.
</p>
<p>
  Its second moeity, <i>O(max(input))</i>, emanates from the resting threads, the same are awoken in a sequence commensurate to each element's represented duration; the largest among which, denoted as <i>max(input)</i>, produces the worst case.
</p>
<p>
  The two constituents' champarty produces sleep sort's estimated complexity:
  <div><i>O(sleep_sort) = O(insertionTime) + O(maximumDelayTime) = O(N log(N) + max(input))</i></div>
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
  <div>[belwariar2023sleepsort]</div>
  <div>Rachit Belwariar, <i>Sleep Sort – The King of Laziness / Sorting while Sleeping</i>, November 16th, 2023</div>
  <div><a href="https://www.geeksforgeeks.org/sleep-sort-king-laziness-sorting-sleeping/" target="_blank">https://www.geeksforgeeks.org/sleep-sort-king-laziness-sorting-sleeping/"</a></div>
  <div>Notes:
    <ul>
      <li>Describes the sleep sort algorithm.</li>
      <li>Provides implementations in the programming languages C, C#, Java, and Python 3.</li>
      <li>Proffers an assumption regarding the time complexity:
        <ul>
          <li>
            Assumes an overall time complexity of
              <div><i>O(N * log(N) + max(input))</i>,</div>
            where
            <div>
              <div><i>input</i> — the input array</div>
              <div><i>N</i> — number of elements in the input array.</div>
            </div>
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
                     imposes the estimate of <i>O(N * log(N))</i>.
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
                  ⇒ Hence it will take a maximum of <i>O(max(input))</i> for
                     the largest element's thread to awake.
                </div>
              </li>
            </ul>
          </li>
        </ul>
      </li>
    </ul>
  </div>
<p>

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
  <div>[ionescu2016bordeauxthreads]</div>
  <div>Stelian Ionescu, <i>Bordeaux Threads project</i>, May 21st, 2016</div>
  <div><a href="https://bordeaux-threads.common-lisp.dev/" target="_blank">https://bordeaux-threads.common-lisp.dev/</a></div>
  <div>Notes:
    <ul>
      <li>Describes the Common Lisp concurrency library "Bordeaux Threads".</li>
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
        the operating system's process scheduler.</li>
      <li>
        Adduces the conjecture that the sleep sort algorithm fails if any
        of the numbers is smaller than the amount of time requisite for the
        original list's processing.
        o As an example: if a million numbers had to be sorted, with the
          first being equal to 2, the last equaling 1, the printing of 2
          would precede the other elements' output.
      </li>
      <li>Mentions that the current Linux scheduler (at the time of the writing)
        ostends a scheduling time of O(logN), whereas the older scheduler,
        in the versions less than or equal to 2.6.22, exhibited O(1).</li>
      <li>One user's suggestion for an enhancement:
        <ol>
          <li>Determine the input list's length, N.</li>
          <li>
            <div>For each element list[i] at position i:</div>
            <div>&nbsp;&nbsp;sleep (list[i] + n - i) ticks.</div>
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
  <div>[stackoverflow2020q59601665]<div>
  <div>The Stack Overflow contributors, <i>Trying to fork a process in bash script</i>, January 5th, 2020</div>
  <div><a href="https://stackoverflow.com/questions/59601665/trying-to-fork-a-process-in-bash-script" target="_blank">https://stackoverflow.com/questions/59601665/trying-to-fork-a-process-in-bash-script</a></div>
  <div>Notes:
    <ul>
      <li>Discusses the forking of processes in bash, realized via the <code>&</code> option.</li>
      <li>Mentions that an immediate "fork" command is not available in bash.</li>
      <li>Instead, its effect can be simulated via <code>&</code>.</li>
  </div>
</p>

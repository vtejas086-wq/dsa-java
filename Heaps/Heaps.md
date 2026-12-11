# Heaps — Memory Palace & Complete Guide

> **How to read this guide:** Every concept is anchored to a **Daily real stories** (the *Memory Palace* technique). Walk through the gym in order to recall the rules, formulas, edge cases, and code effortlessly.
>
> **Core Mental Rule:** **Younger = Smaller value** (Min-Heap) | **Older = Larger value** (Max-Heap)

---

## The Gym Memory Palace (Concept Map)

| Gym Scene | Topic Covered | Key Takeaway | Time / Space |
| :--- | :--- | :--- | :--- |
| **1. Outside the Gym** | Connecting Ropes | Always tie the **2 smallest** ropes first using a Min-Heap | $O(N \log N)$ / $O(N)$ |
| **2. Hat Hanger** | Heap Definition & Array Math | `CBT` + `HOP`; hooks `2i+1`, `2i+2`, `(i-1)/2` | — |
| **3. Newbie Joins** | Insertion (`heapifyUp`) | Hang at the **end**, bubble **up** until parent is younger | $O(\log N)$ / $O(1)$ |
| **4. Going Home** | Extract-Min (`heapifyDown`) | Swap `0` with `last`, remove `last`, sink **down** (guard right hook!) | $O(\log N)$ / $O(1)$ |
| **5. Closing Time** | In-Place Build Heap | Skip leaves; `heapifyDown` from `N/2 - 1` down to `0` | **$O(N)$** / $O(1)$ |

---

## Scene 1: Outside the Gym — *Connecting Ropes (Why We Need Heaps)*

**The Story:** 
Before you enter the gym, the owner hands you ropes of different lengths (e.g., `[2, 5, 3, 2, 6]`) and asks you to tie them into one rope. Every tie costs the sum of the two ropes' lengths. You bring a **magic heap-shaped bucket**: you pull out the **2 shortest ropes**, tie them, add that cost to your bill, and drop the combined rope back into the bucket—repeating until only **1 rope** remains, then hand the minimum total cost to the owner.

### Why always pick the 2 smallest first?
Suppose you have 3 ropes `x < y < z`:
* Tie `x, y` first $\rightarrow$ `(x + y) + ((x + y) + z)` = **`2x + 2y + z`** *(smallest counted twice — cheapest!)*
* Tie `y, z` first $\rightarrow$ `(y + z) + ((y + z) + x)` = **`x + 2y + 2z`** *(largest counted twice — most expensive!)*

**Example (`[2, 5, 3, 2, 6]`):**
1. Tie `2 + 2 = 4` (bucket: `[3, 4, 5, 6]`, cost = `4`)
2. Tie `3 + 4 = 7` (bucket: `[5, 6, 7]`, cost = `4 + 7 = 11`)
3. Tie `5 + 6 = 11` (bucket: `[7, 11]`, cost = `11 + 11 = 22`)
4. Tie `7 + 11 = 18` (bucket: `[18]` $\rightarrow$ **stop, 1 rope left!**, total = **`40`**)

* **Slow way (Idea 1 — Insertion Sort):** Re-sorting the array after every tie $\rightarrow$ **$O(N^2)$** time, $O(1)$ space.
* **Fast way (Idea 2 — Min-Heap):** Insert & remove take $O(\log N)$ each $\rightarrow$ **$O(N \log N)$** time, **$O(N)$** space.

---

## Scene 2: Inside the Door — *The Heap Hat Hanger*

**The Story:** 
Inside the gym is a **heap-shaped hat hanger** (a Binary Tree) with **two strict rules**:
1. **Complete Binary Tree (`C.B.T.`):** Every level must be filled **left to right** with no empty hooks in the middle.
2. **Heap Order Property (`H.O.P.`):**
 * **Min-Heap:** The **youngest** hat sits at the top (`parent <= left` and `parent <= right`).
 * **Max-Heap:** The **oldest** hat sits at the top (`parent >= left` and `parent >= right`).

### Hook Numbers (0-Indexed Array Mapping)
Because `C.B.T.` leaves zero gaps, we can store the entire tree in a flat array (`0, 1, 2, ...`). Look at hook **`i`**:
* **Left arm hook:** `2 * i + 1`
* **Right arm hook:** `2 * i + 2`
* **Parent hook above:** `(i - 1) / 2` *(integer division)*

> **Memory Hook:** **L**eft comes before **R**ight alphabetically $\rightarrow$ **+1** for Left, **+2** for Right.

---

## Scene 3: A Newbie Joins — *Insertion (`heapifyUp`)*

**The Story:** 
A **newbie** walks in who is younger than everyone else.
1. To protect the **`C.B.T.` rule**, he hangs his hat on the **very last empty hook** (`index = size - 1`).
2. That breaks the **`H.O.P.` rule** (a younger hat is sitting below an older hat!).
3. So his hat is repeatedly compared with its **parent hook** `(i - 1) / 2` and **swapped upward** until either:
 * It reaches the top (`i == 0`), **OR**
 * Its parent is already younger (`heap[parent] <= heap[i]` $\rightarrow$ `break`).

* **Complexity:** Travels at most the height of the tree $\rightarrow$ **$O(\log N)$**.

---

## Scene 4: After Workout — *Extract-Min & `heapifyDown`*

**The Story:** 
After the workout, the **youngest member** wants to go home with his hat (which is at the very top, index `0`). Removing index `0` directly would leave a hole and ruin `C.B.T.`, so:
1. **Swap** the top hat (`0`) with the **last hat** (`size - 1`).
2. **Remove** the last hat (`size--`) and hand it to the youngest member.
3. Now an older hat is sitting on top, so **`heapifyDown`** sinks it down: compare `parent` with its `left` and `right` child hooks, swap with the **youngest (minimum)** of the three, and repeat while `2 * i + 1 < size`.

> **Critical Edge Case (The "One-Armed Hook"):** 
> Checking `2 * i + 1 < size` only guarantees a **left** child exists—the **right** child (`2 * i + 2`) might be out of bounds (`>= size`)! Always check `right < size` before reading `heap[right]`.

* **Complexity:** **$O(\log N)$**.

---

## Scene 5: Closing Time Cleanup — *In-Place Build Heap in $O(N)$*

**The Story:** 
At closing time, `N` random hats are dumped onto all `0..N-1` hooks in total chaos. How do we turn this raw array into a valid Min-Heap?
* **Naive Idea 1:** Sort the array $\rightarrow$ $O(N \log N)$.
* **Naive Idea 2:** Call `insert()` $N$ times $\rightarrow$ $O(N \log N)$.
* **Smart Idea 3 (Bottom-Up Cleanup):**
 * Look at the **bottom row (leaf hooks)** — they make up half the gym (`N/2` hats) and have **no hooks below them**, so they *already* obey the Heap rule! Skip them.
 * Start at the **last parent hook** (parent of the last leaf `N - 1`):
 $$\text{firstNonLeaf} = \frac{(N - 1) - 1}{2} = \frac{N}{2} - 1$$
 * Walk **backwards** (`i = N/2 - 1` down to `0`) and run **`heapifyDown(i)`** on each parent.

### Why is Build Heap $O(N)$ instead of $O(N \log N)$?
Most hats barely sink at all:
* Bottom `N/2` leaves $\rightarrow$ **0** swaps
* Next level (`N/4` nodes) $\rightarrow$ at most **1** swap
* Next level (`N/8` nodes) $\rightarrow$ at most **2** swaps
* Only **1** node (the root) can travel all $\log N$ levels

$$\text{Total Swaps} = \frac{N}{2}\cdot 0 + \frac{N}{4}\cdot 1 + \frac{N}{8}\cdot 2 + \frac{N}{16}\cdot 3 + \dots = \frac{N}{2}\underbrace{\left(\frac{1}{2} + \frac{2}{4} + \frac{3}{8} + \dots\right)}_{S}$$

Using $S - \frac{1}{2}S$:
$$\frac{S}{2} = \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots = \frac{1/2}{1 - 1/2} = 1 \implies S = 2$$

$$\text{Total Swaps} = \frac{N}{2} \times 2 = N \implies \mathbf{O(N)}$$


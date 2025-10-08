## 🧩 Problem Summary

You’re given a linked list and an integer `x`.
You must **rearrange the list** so that:

* All nodes with values **less than `x`** come **before** nodes **greater than or equal to `x`**.
* You must preserve the **original relative order** of nodes in each group.

---

### 🔹 Example

**Input:**
`head = [1,4,3,2,5,2], x = 3`

**Output:**
`[1,2,2,4,3,5]`

---

## 💡 Intuition

You can use **two dummy lists**:

* One for values `< x` (let’s call it `before`)
* One for values `≥ x` (call it `after`)

Then connect them:

```
before → after
```

---

## ⚙️ C++ Code

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
public:
    ListNode* partition(ListNode* head, int x) {
        // Dummy heads for two lists
        ListNode* beforeHead = new ListNode(0);
        ListNode* afterHead = new ListNode(0);

        // Pointers to track current nodes
        ListNode* before = beforeHead;
        ListNode* after = afterHead;

        while (head != nullptr) {
            if (head->val < x) {
                before->next = head;
                before = before->next;
            } else {
                after->next = head;
                after = after->next;
            }
            head = head->next;
        }

        // Close the "after" list
        after->next = nullptr;

        // Connect the two lists
        before->next = afterHead->next;

        // Final head is the start of 'before' list
        return beforeHead->next;
    }
};
```

---

## 🧠 Explanation

| Step | Action                                                                 |
| ---- | ---------------------------------------------------------------------- |
| 1    | Create two separate linked lists — one for `< x`, one for `≥ x`.       |
| 2    | Traverse the original list once.                                       |
| 3    | Append each node to the appropriate list.                              |
| 4    | Connect the end of the “before” list to the start of the “after” list. |
| 5    | Return the head of the combined list.                                  |

---

## ⏱️ Complexity

* **Time:** O(n) — one pass through the list
* **Space:** O(1) — no extra data structures (just pointers)


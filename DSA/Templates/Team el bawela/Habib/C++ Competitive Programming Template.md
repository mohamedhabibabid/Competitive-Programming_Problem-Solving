# C++ Competitive Programming Template

Nov 29, 2026 · @hbib

This template collects your 35 Ideone snippets in the 12 groups you gave them, each with its code, an explanation and its complexity.

## Setup

Paste this header above any fragment in the groups below; most of your Ideone fragments failed to compile only because it was missing.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
// #define int ll   // used by the full programs in groups 3, 7, 8, 9, 10 and 12 (then main is "signed main")
```

Full-program skeleton used by the complete snippets:

```cpp
void solve(int tc) {
    // read input, call the structures
}

signed main() {
    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

Conventions across the template:

- Fenwick trees (BIT) are 1-indexed; segment trees are 0-indexed with half-open ranges \[l, r).
- Segment tree size is rounded up to a power of two (`tree_size`), children of node `i` are `2i+1` and `2i+2`.
- Every segment tree has the same skeleton: `Node` (data + neutral constructor), `merge`, `build`, `set`/`update`, `get_range`. Only `Node` and `merge` change between variants.
- Each snippet title links to its Ideone page.

## Group 1: Sparse Table and Fenwick tree

Use a Sparse Table for static arrays with idempotent operations (min, max, gcd, AND, OR) and a Fenwick tree for sums that change.

### [Sparse Table](https://ideone.com/RXGHnM)

Precomputes `data[k][i]` = answer for the block of length 2^k starting at `i`. A query covers \[l, r\] with two overlapping blocks of length 2^floor(log2(len)), which is valid only when `op(x, x) = x`. Change `merge` to switch the operation (here: min). Both ends of `get(l, r)` are inclusive.

**Complexity:** build O(n log n) time and memory, query O(1).

```cpp
struct SparseTable {
    vector<vector<int>> data;
    vector<int> logs;

    int merge(int &lf, int &ri) {
        return min(lf, ri);// change the operation, must be "op(x, x) = x"
    }

    SparseTable(vector<int> &arr) {
        int n = arr.size();

        logs.assign(n + 1, 0);
        for (int i = 2; i <= n; ++i)
            logs[i] = logs[i / 2] + 1;

        data.assign(logs[n] + 1, vector<int>(n));
        data[0] = arr;

        for (int i = 1; i <= logs[n]; ++i) {
            int len = 1 << i;
            for (int j = 0; j + len <= n; ++j)
                data[i][j] = merge(data[i - 1][j], data[i - 1][j + (len >> 1)]);
        }
    }

    int get(int l, int r) {
        int len = r - l + 1;
        int level = logs[len];
        return merge(data[level][l], data[level][r - (1 << level) + 1]);
    }
};
```

### [Fenwick tree (BIT)](https://ideone.com/2ubVGY)

1-indexed binary indexed tree over `long long`. `add` updates a point, `get(idx)` returns the prefix sum, `get(l, r)` the range sum, and `set` overwrites a point by adding the difference. The `cout << old` line inside `set` is a leftover debug print; delete it before submitting.

**Complexity:** O(log n) per operation, O(n) memory.

```cpp
struct BIT { // 1-indexed
    int n;
    vector<long long> b;

    BIT(int _n) {
        n = _n;
        b.assign(n + 1, 0);
    }

    void add(int idx, int v) { // arr[idx] += v
        while (idx <= n) {
            b[idx] += v;
            idx += idx & -idx;
        }
    }

    long long get(int idx) { // from 1 to idx
        long long ans = 0;
        while (idx > 0) {
            ans += b[idx];
            idx -= idx & -idx;
        }
        return ans;
    }

    long long get(int l, int r) { // from l ro r
        return get(r) - get(l - 1);
    }

    void set(int idx, int v) { // arr[idx] = v
        int old = get(idx, idx);
        cout << old << '\n';
        add(idx, -old + v);
    }
};
```

## Group 2: Fenwick descent, multiset, coordinate compression

These three snippets turn the Fenwick tree into an order-statistics structure (find the k-th element) and map large values to compact 1-based indices.

### [Fenwick constructor and lower\_bound](https://ideone.com/Cn4iDG)

Two fragments to drop into the `BIT` struct from Group 1. The constructor rounds `n` up to a power of two so `lower_bound` can walk down the implicit tree from the highest power of two: at each step it skips a whole block if that block's sum is still below the target. The result is the smallest index whose prefix sum is at least `sum`. This needs non-negative values. A target above the total overflows to `n + 1` (the original comment says ">=", but a target equal to the total still returns a valid index).

**Complexity:** O(log n) per `lower_bound`.

```cpp
BIT(int _n) {
    n = 1;
    while (n < _n) n <<= 1;
    b.assign(n + 1, 0);
}

////////////////

// if sum >= tot array sum, it will return the next power of two + 1
int lower_bound(long long sum) {
    int skip = 0;
    for (int step = n; step > 0; step >>= 1) {
        if(b[skip + step] < sum) {
            sum -= b[skip + step];
            skip += step;
        }
    }
    return skip + 1;
}
```

### [MultiSet on a Fenwick tree](https://ideone.com/8c2cKT)

A sorted multiset of values in \[1, n\] stored as counts in a Fenwick tree. `insert` and `erase` take an optional count (erase is clamped to what is present), `size()` is the root block `b[n]`, `get(l, r)` counts elements with values in \[l, r\], and `ms[k]` returns the k-th smallest element (1-based) or -1 if there are fewer than k. A global instance `ms(1e6)` is declared at the end; adjust the size to your value range.

**Complexity:** O(log n) per operation, O(n) memory.

```cpp
struct MultiSet {
    int n;
    vector<int> b;

    MultiSet(int _n) {
        n = 1;
        while (n < _n) n <<= 1;
        b.assign(n + 1, 0);
    }

    int get(int idx) {
        int ans = 0;
        while (idx > 0) {
            ans += b[idx];
            idx -= idx & -idx;
        }
        return ans;
    }

    int get(int l, int r) {
        return get(r) - get(l - 1);
    }

    void insert(int val, int cnt) {
        while (val <= n) {
            b[val] += cnt;
            val += val & -val;
        }
    }
    void insert(int val) {
        insert(val, 1);
    }
    void erase(int val, int cnt) {
        int tot = get(val, val);
        cnt = min(cnt, tot);
        insert(val, -cnt);
    }
    void erase(int val) {
        erase(val, 1);
    }
    int size() {
        return b[n];
    }

    // if sum >= tot array sum, it will return the next power of two + 1
    int lower_bound(int sum) {
        if(sum > b[n])
            return -1;

        int skip = 0;
        for (int step = n; step > 0; step >>= 1) {
            if(b[skip + step] < sum) {
                sum -= b[skip + step];
                skip += step;
            }
        }
        return skip + 1;
    }

    int operator[](int idx) {
        return lower_bound(idx);
    }
} ms(1e6);
```

### [Coordinate compression](https://ideone.com/V35pxR)

Sorts the collected values, removes duplicates, and builds `get_id` that maps a value to its 1-based rank, ready to index a Fenwick or segment tree. `comp` must already hold every value you will query. Keep this inside a function: a lambda with a capture-default (`[&]`) is not allowed at global scope, which is what the Ideone error was about.

**Complexity:** O(n log n) to build, O(log n) per `get_id`.

```cpp
sort(comp.begin(), comp.end());
comp.erase(unique(comp.begin(), comp.end()), comp.end());
auto get_id=[&](int val) {
    return lower_bound(comp.begin(), comp.end(), val) - comp.begin() + 1;
};
```

## Group 3: Segment tree variants

All five share one iterative-size, recursive-walk skeleton; to adapt it, change `Node`, `merge`, and the query that reads the result. Ranges are half-open \[l, r) and 0-indexed. Complexity for all: build O(n), point update and range query O(log n), memory O(2 \* tree\_size).

### [Sum segment tree (base)](https://ideone.com/g5PW4Q)

The base version: `Node` stores a sum (neutral value 0), `set(idx, val)` assigns one position, `get_range(l, r)` returns the sum over \[l, r). Leaves past the end of the input keep the neutral value.

```cpp
struct Node {
    long long sum;
    Node () : sum(0){}
    Node (int x) : sum(x){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.sum = lf.sum + ri.sum;
        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }
        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    void set(int idx, int val, int node, int lx, int rx) {
        if(rx - lx == 1) {
            SegData[node] = Node(val);
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid)
            set(idx, val, 2 * node + 1, lx, mid);
        else
            set(idx, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void set(int idx, int val) {
        set(idx, val, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);
        return merge(lf, ri);
    }
    long long get_range(int l, int r) { // R not included
        return get_range(l, r, 0, 0, tree_size).sum;
    }
};
```

### [Minimum and its count (full program)](https://ideone.com/IXAARg)

A complete program. `Node` keeps the minimum and how many times it occurs; `merge` takes the smaller minimum and adds the counts of the children that equal it. Input: `n q`, the array, then `q` operations: `1 idx v` sets a value, anything else is `l r` and prints `min count` for \[l, r). `#define int ll` makes every `int` 64-bit.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll

struct Node {
    int mn, cnt;
    Node () : mn(2e9), cnt(0){}
    Node (int x) : mn(x), cnt(1){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.mn = min(lf.mn, ri.mn);
        if(lf.mn == ans.mn) ans.cnt += lf.cnt;
        if(ri.mn == ans.mn) ans.cnt += ri.cnt;
        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }
        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    void set(int idx, int val, int node, int lx, int rx) {
        if(rx - lx == 1) {
            SegData[node] = Node(val);
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid)
            set(idx, val, 2 * node + 1, lx, mid);
        else
            set(idx, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void set(int idx, int val) {
        set(idx, val, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);
        return merge(lf, ri);
    }
    Node get_range(int l, int r) { // R not included
        return get_range(l, r, 0, 0, tree_size);
    }
};

void solve(int tc) {

    int n, q; cin >> n >> q;
    vector<int> arr(n);
    for (int i = 0; i < n; ++i) {
        cin >> arr[i];
    }

    SegTree st(n);
    st.build(arr);

    while (q--) {
        int op; cin >> op;
        if(op == 1) {
            int idx, v; cin >> idx >> v;
            st.set(idx, v);
        }
        else {
            int l, r; cin >> l >> r;
            auto ans = st.get_range(l, r);
            cout << ans.mn << ' ' << ans.cnt << '\n';
        }
    }

}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

### [Maximum subarray sum in a range](https://ideone.com/5GJbbA)

Each node stores four values: best subarray `mx`, best prefix `pref`, best suffix `suff`, and total `sum`. Merging two halves gives `mx = max(left.mx, right.mx, left.suff + right.pref)`, and the prefix and suffix extend across the boundary using the totals. `get_range` returns `.mx`, the best non-empty subarray; if an empty subarray is allowed, take `max(0, answer)`. The neutral value uses -1e18 so a missing side never wins.

```cpp
const long long oo = 1e18;
struct Node {
    long long mx, pref, suff, sum;
    Node () : mx(-oo), pref(-oo), suff(-oo), sum(0){}
    Node (int x) : mx(x), pref(x), suff(x), sum(x){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.mx = max({lf.mx, ri.mx, lf.suff + ri.pref});
        ans.pref = max(lf.pref, lf.sum + ri.pref);
        ans.suff = max(ri.suff, ri.sum + lf.suff);
        ans.sum = lf.sum + ri.sum;
        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }
        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    void set(int idx, int val, int node, int lx, int rx) {
        if(rx - lx == 1) {
            SegData[node] = Node(val);
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid)
            set(idx, val, 2 * node + 1, lx, mid);
        else
            set(idx, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void set(int idx, int val) {
        set(idx, val, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);
        return merge(lf, ri);
    }
    long long get_range(int l, int r) { // R not included
        return get_range(l, r, 0, 0, tree_size).mx;
    }
};
```

### [Bit flip and k-th one](https://ideone.com/RUwuFL)

A 0/1 array where `set(idx)` flips a bit (`sum ^= 1` at the leaf) instead of assigning. `get_range` counts the ones in \[l, r). `kth(cnt)` returns the 0-based index of the cnt-th one (cnt is 1-based) by walking down: go left when the left child holds at least `cnt` ones, otherwise subtract the left count and go right. It assumes at least `cnt` ones exist.

```cpp
struct Node {
    long long sum;
    Node () : sum(0){}
    Node (int x) : sum(x){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.sum = lf.sum + ri.sum;
        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }
        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    void set(int idx, int node, int lx, int rx) {
        if(rx - lx == 1) {
            SegData[node].sum ^= 1;
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid)
            set(idx, 2 * node + 1, lx, mid);
        else
            set(idx, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void set(int idx) {
        set(idx, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);
        return merge(lf, ri);
    }
    long long get_range(int l, int r) { // R not included
        return get_range(l, r, 0, 0, tree_size).sum;
    }

    int kth(int cnt, int node, int lx, int rx) {
        if(rx - lx == 1)
            return lx;

        int mid = (lx + rx) >> 1;
        int lf_sum = SegData[2 * node + 1].sum;
        if(lf_sum >= cnt)
            return kth(cnt, 2 * node + 1, lx, mid);
        return kth(cnt - lf_sum, 2 * node + 2, mid, rx);
    }
    int kth(int cnt) {
        return kth(cnt, 0, 0, tree_size);
    }
};
```

### [First index with value >= x](https://ideone.com/RvkWIh)

A max tree whose `find_first(l, r, x)` returns the first index in \[l, r) holding a value of at least `x`, or -1 if none. It skips any node outside the range or whose maximum is below `x`, then descends left first and only tries the right child if the left failed.

```cpp
struct Node {
    int mx;
    Node () : mx(-2e9){}
    Node (int x) : mx(x){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.mx = max(lf.mx, ri.mx);
        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }
        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    void set(int idx, int val,int node, int lx, int rx) {
        if(rx - lx == 1) {
            SegData[node] = Node(val);
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid)
            set(idx, val, 2 * node + 1, lx, mid);
        else
            set(idx, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void set(int idx, int val) {
        set(idx, val, 0, 0, tree_size);
    }

    int find_first(int l, int r, int x, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return -1;
        if(SegData[node].mx < x)
            return -1;
        if(rx - lx == 1)
            return lx;

        int mid = (lx + rx) >> 1;
        int ans = find_first(l, r, x, 2 * node + 1, lx, mid);
        if(ans == -1)
            ans = find_first(l, r, x, 2 * node + 2, mid, rx);
        return ans;
    }
    int find_first(int l, int r, int x) {
        return find_first(l, r, x, 0, 0, tree_size);
    }
};
```

## Group 4 (DST): dynamic segment tree and friends

You labelled this group "DST"; the first snippet is a dynamic segment tree and the other three are merge sort trees and a range-OR tree paired with an AND sparse table.

### [Dynamic segment tree](https://ideone.com/qn79Bt)

Nodes are allocated only when an update touches them, so the index range can be huge (for example up to 1e9) while memory stays proportional to the number of updates. `DynamicSegTree(l, r)` covers the inclusive range \[l, r\]; `update(idx, val)` adds `val` at a point and `query(l, r)` returns the sum over the half-open range \[l, r). A missing child means "sum 0", so queries never allocate. Nodes are never freed, which is fine for a single test.

**Complexity:** O(log C) per update and query, memory O(updates \* log C) where C is the range size.

```cpp
struct TreeNode {
    long long sum = 0;
    TreeNode *left = nullptr, *right = nullptr;
    void update(int val) {
        sum += val;
    }
};

using Node = TreeNode*;

struct DynamicSegTree {
    int L, R;
    Node root;

    DynamicSegTree(int l, int r) {
        L = l;
        R = r + 1;
        root = new TreeNode();
    }

    void update(int idx, int val, Node &node, int lx, int rx) {
        if(rx - lx == 1) {
            node->update(val);
            return;
        }

        int mid = (lx + rx) >> 1;
        if(idx < mid) {
            if(node->left == nullptr) node->left = new TreeNode();
            update(idx, val, node->left, lx, mid);
        }
        else {
            if(node->right == nullptr) node->right = new TreeNode();
            update(idx, val, node->right, mid, rx);
        }

        node->sum = (node->left == nullptr ? 0 : node->left->sum) +
                    (node->right == nullptr ? 0 : node->right->sum);
    }
    void update(int idx, int val) {
        update(idx, val, root, L, R);
    }

    long long query(int l, int r, Node &node, int lx, int rx) {

        // Neutral value
        if(lx >= r || rx <= l)
            return 0;

        // Size we need in the query = min(rx, r) - max(lx, l)
        if(node == nullptr)
            return 0;
        if(lx >= l && rx <= r)
            return node->sum;

        int mid = (lx + rx) >> 1;
        long long left = query(l, r, node->left, lx, mid);
        long long right = query(l, r, node->right, mid, rx);
        return left + right;
    }
    long long query(int l, int r) {
        return query(l, r, root, L, R);
    }
};
```

### [Merge sort tree: count of values <= k](https://ideone.com/8H8Ny1)

Every node stores the sorted values of its range, built by merging its children. `less_equal(l, r, k, node, lx, rx)` counts elements <= k inside \[l, r) by binary searching (`upper_bound`) in each fully covered node. This snippet has no convenience wrappers: call `build(arr, 0, 0, tree_size)` and `less_equal(l, r, k, 0, 0, tree_size)`.

**Complexity:** build O(n log n) time and memory, query O(log^2 n).

```cpp
struct MergeSortTree {
    int tree_size;
    vector<vector<int>> SegData;

    MergeSortTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, {});
    }

    vector<int> merge(const vector<int> &lf, const vector<int> &ri) {
        int n = lf.size(), m = ri.size();
        vector<int> ans(n + m);

        int i = 0, j = 0, k = 0;
        while (i < n && j < m) {
            if(lf[i] < ri[j])
                ans[k++] = lf[i++];
            else
                ans[k++] = ri[j++];
        }

        while (i < n)
            ans[k++] = lf[i++];
        while (j < m)
            ans[k++] = ri[j++];

        return ans;
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = {arr[lx]};
            return;
        }

        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);

        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }

    int less_equal(int l, int r, int k, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return 0;
        if(lx >= l && rx <= r) {
            auto &vec = SegData[node];
            return upper_bound(vec.begin(), vec.end(), k) - vec.begin();
        }

        int mid = (lx + rx) >> 1;
        int left = less_equal(l, r, k, 2 * node + 1, lx, mid);
        int right = less_equal(l, r, k, 2 * node + 2, mid, rx);
        return left + right;
    }
};
```

### [Merge sort tree with prefix sums](https://ideone.com/9r8ZLW)

Same tree, but `merge` also returns the prefix sums of the merged list. `less_equal` then returns the sum of the elements <= k in \[l, r) (not their count) by reading the prefix sum at the `upper_bound` position, and it has the `less_equal(l, r, k)` and `build(arr)` wrappers. The sums are stored in `int`; switch the vectors to `long long` if they can exceed 2^31.

**Complexity:** build O(n log n) time and memory, query O(log^2 n).

```cpp
struct MergeSortTree {
    int tree_size;
    vector<vector<int>> SegData;
    vector<vector<int>> prefixes;

    MergeSortTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, {});
        prefixes.assign(2 * tree_size, {});
    }

    pair<vector<int>, vector<int>> merge(const vector<int> &lf, const vector<int> &ri) {
        int n = lf.size(), m = ri.size();
        vector<int> ans(n + m);

        int i = 0, j = 0, k = 0;
        while (i < n && j < m) {
            if(lf[i] < ri[j])
                ans[k++] = lf[i++];
            else
                ans[k++] = ri[j++];
        }

        while (i < n)
            ans[k++] = lf[i++];
        while (j < m)
            ans[k++] = ri[j++];

        vector<int> pref = ans;
        for (int l = 1; l < pref.size(); ++l)
            pref[l] += pref[l - 1];

        return {ans, pref};
    }

    void build(const vector<int> &arr, int node, int lx, int rx) {
        if (rx - lx == 1) {
            if (lx < arr.size()) {
                SegData[node] = {arr[lx]};
                prefixes[node] = {arr[lx]};
            }
            return;
        }

        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);

        auto [X, Y] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
        SegData[node] = X;
        prefixes[node] = Y;
    }
    void build(const vector<int> &arr) {
        build(arr, 0, 0, tree_size);
    }

    int less_equal(int l, int r, int k, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return 0;
        if(lx >= l && rx <= r) {
            auto &vec = SegData[node];
            auto &pref = prefixes[node];

            int idx = upper_bound(vec.begin(), vec.end(), k) - vec.begin() - 1;
            if(idx >= 0)
                return pref[idx];
            else
                return 0;
        }

        int mid = (lx + rx) >> 1;
        int left = less_equal(l, r, k, 2 * node + 1, lx, mid);
        int right = less_equal(l, r, k, 2 * node + 2, mid, rx);
        return left + right;
    }

    int less_equal(int l, int r, int k) {
        return less_equal(l, r, k, 0, 0, tree_size);
    }
};
```

### [Range OR tree plus AND sparse table](https://ideone.com/etPDdF)

Two structures in one snippet. The `SegTree` needs no propagation: `set(l, r, val)` ORs `val` into the O(log n) nodes that exactly cover \[l, r), and `get(idx)` ORs the tags on the path from the root to leaf `idx`, giving the OR of every update that covered that position. The `SparseTable` is the Group 1 table with `merge` switched to AND (AND is idempotent). A typical pairing is constructing an array from range-AND constraints: OR each constraint's value into its range, read every position, then verify each constraint with the AND sparse table.

**Complexity:** O(log n) per range update and point read; sparse table build O(n log n), query O(1).

```cpp
struct Node {
    long long added_value;
    Node () : added_value(0){}
};

struct SegTree {
    int tree_size;
    vector<Node> SegData;
    SegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    void set(int l, int r, int val, int node, int lx, int rx) {
        if(lx >= r || rx <= l)
            return;
        if(lx >= l && rx <= r) {
            SegData[node].added_value |= val;
            return;
        }

        int mid = (lx + rx) >> 1;
        set(l, r, val, 2 * node + 1, lx, mid);
        set(l, r, val, 2 * node + 2, mid, rx);
    }

    void set(int l, int r, int val) {
        set(l, r, val, 0, 0, tree_size);
    }

    long long get(int idx, int node, int lx, int rx) {
        if(rx - lx == 1)
            return SegData[node].added_value;

        int mid = (lx + rx) >> 1;
        long long ans = SegData[node].added_value;
        if(idx < mid)
            ans |= get(idx, 2 * node + 1, lx, mid);
        else
            ans |= get(idx, 2 * node + 2, mid, rx);

        return ans;
    }
    long long get(int idx) { // R not included
        return get(idx, 0, 0, tree_size);
    }
};

struct SparseTable {
    vector<vector<int>> data;
    vector<int> logs;

    int merge(int &lf, int &ri) {
        return lf & ri;// change the operation, must be "op(x, x) = x"
    }

    SparseTable(vector<int> &arr) {
        int n = arr.size();

        logs.assign(n + 1, 0);
        for (int i = 2; i <= n; ++i)
            logs[i] = logs[i / 2] + 1;

        data.assign(logs[n] + 1, vector<int>(n));
        data[0] = arr;

        for (int i = 1; i <= logs[n]; ++i) {
            int len = 1 << i;
            for (int j = 0; j + len <= n; ++j)
                data[i][j] = merge(data[i - 1][j], data[i - 1][j + (len >> 1)]);
        }
    }

    int get(int l, int r) {
        int len = r - l + 1;
        int level = logs[len];
        return merge(data[level][l], data[level][r - (1 << level) + 1]);
    }
};
```

## Group 5: Lazy segment tree

Lazy propagation lets a whole range update cost O(log n): a covered node applies the update to itself, remembers it in `lazy`, and `propagate` pushes it to its children only when a later operation needs to look inside.

### [Range add, range sum](https://ideone.com/PzFNJ7)

`update(l, r, val)` adds `val` to every element of \[l, r) and `get_range(l, r)` returns the sum. `Node::update(val, lx, rx)` adds `val * length` to the sum and accumulates `val` in `lazy`. `propagate` runs at the start of every update and query, hands the pending value to both children, then clears the flag. Note that `val * (rx - lx)` is computed in `int`; add `#define int ll` (or cast) when values and lengths are large.

**Complexity:** O(log n) per update and query.

```cpp
struct Node {
    long long sum;
    long long lazy;
    bool is_lazy;

    Node() : sum(0), lazy(0), is_lazy(0){}
    Node(int x) : sum(x), lazy(0), is_lazy(0){}

    void update(int val, int lx, int rx) {
        sum += val * (rx - lx);
        lazy += val;
        is_lazy = 1;
    }
};

struct LazySegTree {
    int tree_size;
    vector<Node> SegData;

    LazySegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.sum = lf.sum + ri.sum;
        return ans;
    }

    void build(const vector<int> & arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }

        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);

        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> & arr) {
        build(arr, 0, 0, tree_size);
    }

    void propagate(int node, int lx, int rx) {
        if(rx - lx == 1 || SegData[node].is_lazy == 0)
            return;

        int mid = (lx + rx) >> 1;
        SegData[2 * node + 1].update(SegData[node].lazy, lx, mid);
        SegData[2 * node + 2].update(SegData[node].lazy, mid, rx);

        SegData[node].lazy = 0;
        SegData[node].is_lazy = 0;
    }
    void update(int l, int r, int val, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return;
        if(lx >= l && rx <= r) {
            SegData[node].update(val, lx, rx);
            return;
        }

        int mid = (lx + rx) >> 1;
        update(l, r, val, 2 * node + 1, lx, mid);
        update(l, r, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void update(int l, int r, int val) {
        update(l, r, val, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);

        return merge(lf, ri);
    }

    long long get_range(int l, int r) {
        return get_range(l, r, 0, 0, tree_size).sum;
    }
};
```

### [Range add, sum of cubes mod 1e9+7](https://ideone.com/y3GC9F)

The same lazy tree, but each node keeps three sums: of x, of x^2 and of x^3 over its range, all modulo 1e9+7. Adding `v` to every element in a range of length `len` changes them as follows (the code updates `sum3` first, then `sum2`, then `sum1`, so each formula uses the old values):

```latex
\begin{aligned}
S_3 &\leftarrow S_3 + 3vS_2 + 3v^2S_1 + len\cdot v^3 \\
S_2 &\leftarrow S_2 + 2vS_1 + len\cdot v^2 \\
S_1 &\leftarrow S_1 + len\cdot v
\end{aligned}
```

`get_range` returns `sum3`. Caution: `Node(int x)` computes `x * x % mod * x % mod` and `update` computes `(rx - lx) * val` in `int`, which overflows once values pass about 46,000 or the products pass 2^31; use `#define int ll` for large inputs.

**Complexity:** O(log n) per update and query.

```cpp
const int mod = 1e9 + 7;
struct Node {
    long long sum3, sum2, sum1;
    long long lazy;
    bool is_lazy;

    Node() : sum3(0), sum2(0), sum1(0), lazy(0), is_lazy(0){}
    Node(int x) : sum3(x * x % mod * x % mod), sum2(x * x % mod), sum1(x), lazy(0), is_lazy(0){}

    void update(int val, int lx, int rx) {
        sum3 += 3 * val % mod * sum2 % mod +
                3 * val % mod * val % mod * sum1 % mod
                + (rx - lx) * val % mod * val % mod * val % mod;
        sum3 %= mod;
        sum2 += 2 * val % mod * sum1 % mod +
                (rx - lx) * val % mod * val % mod;
        sum2 %= mod;
        sum1 += (rx - lx) * val % mod;
        sum1 %= mod;
        lazy += val;
        lazy %= mod;
        is_lazy = 1;
    }
};

struct LazySegTree {
    int tree_size;
    vector<Node> SegData;

    LazySegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.sum3 = lf.sum3 + ri.sum3;
        ans.sum3 %= mod;
        ans.sum2 = lf.sum2 + ri.sum2;
        ans.sum2 %= mod;
        ans.sum1 = lf.sum1 + ri.sum1;
        ans.sum1 %= mod;
        return ans;
    }

    void build(const vector<int> & arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }

        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);

        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> & arr) {
        build(arr, 0, 0, tree_size);
    }

    void propagate(int node, int lx, int rx) {
        if(rx - lx == 1 || SegData[node].is_lazy == 0)
            return;

        int mid = (lx + rx) >> 1;
        SegData[2 * node + 1].update(SegData[node].lazy, lx, mid);
        SegData[2 * node + 2].update(SegData[node].lazy, mid, rx);

        SegData[node].lazy = 0;
        SegData[node].is_lazy = 0;
    }
    void update(int l, int r, int val, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return;
        if(lx >= l && rx <= r) {
            SegData[node].update(val, lx, rx);
            return;
        }

        int mid = (lx + rx) >> 1;
        update(l, r, val, 2 * node + 1, lx, mid);
        update(l, r, val, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void update(int l, int r, int val) {
        update(l, r, val, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);

        return merge(lf, ri);
    }

    long long get_range(int l, int r) {
        return get_range(l, r, 0, 0, tree_size).sum3;
    }
};
```

## Group 6: Lazy segment tree with arithmetic progressions

### [Add an arithmetic progression, range sum](https://ideone.com/LkXvqy)

`update(l, r, a, d)` adds `a` to position `l`, `a + d` to `l + 1`, `a + 2d` to `l + 2`, and so on up to `r - 1`; `get_range(l, r)` returns the sum. A node that covers `[lx, rx)` inside the update receives the progression restarted at its own first element, `a + (lx - l) * d`, and its sum grows by `L*a + L(L-1)/2 * d` for length `L`. Two progressions add component-wise, so the lazy tag is just the pair `(lazy_a, lazy_d)`. When pushing down, the right child's first term is `a + (rx - lx) / 2 * d` because the left child holds half the range. All fields are `int` in the original, so add `#define int ll` when `L * a` can pass 2^31.

**Complexity:** O(log n) per update and query.

```cpp
struct Node {
    long long sum;
    long long lazy_a, lazy_d;
    bool is_lazy;

    Node() : sum(0), lazy_a(0), lazy_d(0), is_lazy(0){}
    Node(int x) : sum(x), lazy_a(0), lazy_d(0), is_lazy(0){}

    void update(int a, int d, int lx, int rx) {
        int L = (rx - lx);
        sum += L * a + L * (L - 1) / 2 * d;
        lazy_a += a;
        lazy_d += d;
        is_lazy = 1;
    }
};

struct LazySegTree {
    int tree_size;
    vector<Node> SegData;

    LazySegTree(int n) {
        tree_size = 1;
        while (tree_size < n) tree_size <<= 1;
        SegData.assign(2 * tree_size, Node());
    }

    Node merge(const Node &lf, const Node &ri) {
        Node ans = Node();
        ans.sum = lf.sum + ri.sum;
        return ans;
    }

    void build(const vector<int> & arr, int node, int lx, int rx) {
        if(rx - lx == 1) {
            if(lx < arr.size())
                SegData[node] = Node(arr[lx]);
            return;
        }

        int mid = (lx + rx) >> 1;
        build(arr, 2 * node + 1, lx, mid);
        build(arr, 2 * node + 2, mid, rx);

        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void build(const vector<int> & arr) {
        build(arr, 0, 0, tree_size);
    }

    void propagate(int node, int lx, int rx) {
        if(rx - lx == 1 || SegData[node].is_lazy == 0)
            return;

        int mid = (lx + rx) >> 1;
        int a = SegData[node].lazy_a;
        int d = SegData[node].lazy_d;

        SegData[2 * node + 1].update(a, d, lx, mid);
        SegData[2 * node + 2].update(a + (rx - lx) / 2 * d, d, mid, rx);

        SegData[node].lazy_a = 0;
        SegData[node].lazy_d = 0;
        SegData[node].is_lazy = 0;
    }
    void update(int l, int r, int a, int d, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return;
        if(lx >= l && rx <= r) {
            SegData[node].update(a + (lx - l) * d, d, lx, rx);
            return;
        }

        int mid = (lx + rx) >> 1;
        update(l, r, a, d, 2 * node + 1, lx, mid);
        update(l, r, a, d, 2 * node + 2, mid, rx);
        SegData[node] = merge(SegData[2 * node + 1], SegData[2 * node + 2]);
    }
    void update(int l, int r, int a, int d) {
        update(l, r, a, d, 0, 0, tree_size);
    }

    Node get_range(int l, int r, int node, int lx, int rx) {
        propagate(node, lx, rx);
        if(lx >= r || rx <= l)
            return Node();
        if(lx >= l && rx <= r)
            return SegData[node];

        int mid = (lx + rx) >> 1;
        Node lf = get_range(l, r, 2 * node + 1, lx, mid);
        Node ri = get_range(l, r, 2 * node + 2, mid, rx);

        return merge(lf, ri);
    }

    long long get_range(int l, int r) {
        return get_range(l, r, 0, 0, tree_size).sum;
    }
};
```

## Group 7: Digit DP

All three count or sum over every number in \[L, R\] by walking the digits from the most significant one. The strings `L` and `R` are left-padded with zeros to the same length, and two flags track whether the prefix is still tied to a bound:

- `lower` is true once the prefix is already greater than L's prefix (L no longer restricts the next digit).
- `upper` is true once the prefix is already smaller than R's prefix (R no longer restricts the next digit).
- The digit loop runs from `lower ? 0 : L[idx]` to `upper ? 9 : R[idx]`.

### [Digit sum divisible by D](https://ideone.com/PqZJy8)

A fragment. `func(idx, lower, upper, sum)` counts the numbers whose digit sum is 0 modulo `D`, carrying `sum` as the running remainder; at the end (`idx == R.length()`) it returns 1 if the remainder is 0. You must declare the globals `L`, `R`, `D` and `mod`, and fill `dp` with -1 (`memset(dp, -1, sizeof dp)`) before the first call: `func(0, 0, 0, 0)`.

**Complexity:** O(len \* D \* 10) states times transitions, about len \* 4 \* D \* 10 operations.

```cpp
int dp[10000][2][2][100];
int func(int idx, bool lower, bool upper, int sum) {
    if(idx == R.length())
        return sum == 0;

    if(~dp[idx][lower][upper][sum])
        return dp[idx][lower][upper][sum];
    int dl = L[idx] - '0';
    int dr = R[idx] - '0';

    int dL = lower ? 0 : L[idx] - '0';
    int dR = upper ? 9 : R[idx] - '0';

    int ans = 0;
    for (int i = dL; i <= dR; ++i) {
        ans += func(idx + 1, lower || i > dl, upper || i < dr, (sum + i) % D);
        ans %= mod;
    }
    return dp[idx][lower][upper][sum] = ans;
}
```

### [Digit DP with a state machine (full program)](https://ideone.com/SxJHYi)

Counts the numbers in \[L, R\] that are multiples of `m` and have the digit `d` at every even position (counting from the left of the number) and nowhere else, modulo 1e9+7. Input: `m d`, then `L R`. This is the classic "d-magic numbers" pattern. The extra state `st` is 0 while still in leading zeros, 1 at an odd position (the digit must not be `d`) and 2 at an even position (the digit must be `d`); after the first non-zero digit it alternates with `3 - st`. The remainder modulo `m` is carried as `(mod * 10 + i) % m`, and the numbers are padded to 2000 digits. Results are memoized only when both bounds are released, since only then the state does not depend on `L` and `R`. On Ideone it ended with a runtime error because stdin was empty (`m = 0` divides by zero).

**Complexity:** about 2000 \* m \* 3 states with 10 digits each; the table is 2000 x 2 x 2 x 2000 x 3 ints, roughly 190 MB.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;

const int MOD = 1e9 + 7;

string L, R;
int d, m;

int dp[2000][2][2][2000][3];
int func(int idx, bool lower, bool upper, int mod, int st) {

    if(idx == 2000) {
        return !mod;
    }

    if(~dp[idx][lower][upper][mod][st] && upper && lower)
        return dp[idx][lower][upper][mod][st];
    int dl = L[idx] - '0';
    int dr = R[idx] - '0';

    int dL = lower ? 0 : L[idx] - '0';
    int dR = upper ? 9 : R[idx] - '0';

    int ans = 0;
    for (int i = dL; i <= dR; ++i) {

        int new_st;
        if(st == 0) {
            if(i == 0) new_st = 0;
            else new_st = 1;
        }
        else {
            new_st = 3 - st;
        }

        if(new_st == 1 && i == d) continue;
        if(new_st == 2 && i != d) continue;

        ans += func(idx + 1, lower || i > dl, upper || i < dr, (mod * 10 + i) % m, new_st);
        ans %= MOD;
    }
    return dp[idx][lower][upper][mod][st] = ans;
}

void solve(int tc) {


    cin >> m >> d;
    cin >> L >> R;

    reverse(L.begin(), L.end());
    while (L.length() != 2000) L.push_back('0');
    reverse(L.begin(), L.end());

    reverse(R.begin(), R.end());
    while (R.length() != 2000) R.push_back('0');
    reverse(R.begin(), R.end());

    cout << func(0, 0, 0, 0, 0) << '\n';
}

signed main() {

    memset(dp, -1, sizeof dp);

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

### [Sum of digits over a range (full program)](https://ideone.com/0Yst8C)

Prints the total of all digits of every number in \[L, R\], for `t` test cases (input: `t`, then `L R` per case). Numbers are padded to 15 digits. `cnt(idx, lower, upper)` counts how many ways remain to finish the number, and `func` adds `digit * cnt(next) + func(next)` for each digit choice, so each digit's contribution is multiplied by the number of completions. Both functions memoize only the fully released state, so the tables are shared across test cases and cleared once in `main`. `#define int ll` is used.

**Complexity:** constant per test (15 positions x 10 digits x 4 states).

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll


string L, R;

int dp1[15][2][2];
int cnt(int idx, bool lower, bool upper) {
    if(idx == 15)
        return 1;

    if(~dp1[idx][lower][upper] && lower && upper)
        return dp1[idx][lower][upper];

    int dl = L[idx] - '0';
    int dr = R[idx] - '0';

    int dL = lower ? 0 : L[idx] - '0';
    int dR = upper ? 9 : R[idx] - '0';

    int ans = 0;
    for (int i = dL; i <= dR; ++i) {
        ans += cnt(idx + 1, lower || i > dl, upper || i < dr);
    }
    return  dp1[idx][lower][upper] = ans;
}

int dp[15][2][2];
int func(int idx, bool lower, bool upper) {
    if(idx == 15)
        return 0;

    if(~dp[idx][lower][upper] && lower && upper)
        return dp[idx][lower][upper];

    int dl = L[idx] - '0';
    int dr = R[idx] - '0';

    int dL = lower ? 0 : L[idx] - '0';
    int dR = upper ? 9 : R[idx] - '0';

    int ans = 0;
    for (int i = dL; i <= dR; ++i) {
        ans += i * cnt(idx + 1, lower || i > dl, upper || i < dr) + func(idx + 1, lower || i > dl, upper || i < dr);
    }
    return  dp[idx][lower][upper] = ans;
}

void solve(int tc) {

    cin >> L >> R;

    reverse(L.begin(), L.end());
    while (L.length() != 15) L.push_back('0');
    reverse(L.begin(), L.end());

    reverse(R.begin(), R.end());
    while (R.length() != 15) R.push_back('0');
    reverse(R.begin(), R.end());

    cout << func(0, 0, 0) << '\n';
}

signed main() {

    memset(dp, -1, sizeof dp);
    memset(dp1, -1, sizeof dp1);

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

## Group 8 (I / L / T): bitmask and digit DP programs

Three full programs, labelled I, L and T as in your message. I inferred what each one solves from its code; the statements themselves were not in the links.

### [I: minimum number of cliques covering all vertices](https://ideone.com/RkdBOE)

Input: `n m`, then `m` undirected edges `u v` (1-indexed). The program splits the vertices into the fewest groups where every group is a clique. First it marks `comp[mask]` as true when every pair of vertices in `mask` is adjacent (O(2^n \* n^2)). Then `func(mask)` tries every non-empty submask `i` of `mask` that is a clique and takes `1 + func(mask ^ i)`, with `func(0) = 0`. Singletons are always cliques, so the answer never exceeds `n`.

**Complexity:** O(3^n) for the submask DP plus O(2^n \* n^2) preprocessing; memory O(2^n). Practical for n up to about 16 to 18.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;

int n, m;
vector<vector<bool>> matrix;
vector<bool> comp;

vector<int> dp;
int func(int mask) {
    if(mask == 0)
        return 0;


    int &ans = dp[mask];
    if(~ans)
        return ans;
    ans = n;
    for (int i = mask; i; i = (i - 1) & mask) {
        if(comp[i]) {
            ans = min(ans, 1 + func(mask ^ i));
        }
    }
    return ans;
}

void solve(int tc) {

    cin >> n >> m;
    matrix.assign(n, vector<bool>(n));
    for (int i = 0; i < m; ++i) {
        int u, v; cin >> u >> v;
        u--, v--;
        matrix[u][v] = matrix[v][u] = 1;
    }

    comp.assign(1<<n, 0);
    for (int i = 0; i < (1<<n); ++i) {
        vector<int> nodes;
        for (int j = 0; j < n; ++j) {
            if(i >> j & 1)
                nodes.push_back(j);
        }

        bool can = 1;
        for(auto &u : nodes) {
            for(auto &v : nodes) {
                if(u == v) continue;
                if(matrix[u][v] == 0) {
                    can = 0;
                    break;
                }
            }
        }
        comp[i] = can;
    }

    dp.assign(1<<n, -1);
    cout << func((1<<n) - 1) << '\n';
}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

### [L: number in \[l, r\] with the largest digit product](https://ideone.com/mGfRDA)

Input: `l r` as strings. `l` is padded with zeros to the length of `r`. `func(idx, lower, upper, noz)` returns the maximum digit product over completions; `noz` becomes true after the first non-zero digit, so leading zeros multiply by 1 instead of 0. `build` then walks the same states and, at each position, appends the smallest digit that still reaches the optimum, so the printed number is the smallest one with the maximal product. Leading zeros are stripped when printing (nothing is printed if the best number is 0). `#define int ll` keeps products in 64 bits, which covers up to 19 digits.

**Complexity:** about 20 positions x 8 states x 10 digits.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll

string l, r;
int dp[20][2][2][2];
int func(int idx, bool lower, bool upper, bool noz) {
    if(idx == r.size())
        return 1;

    int &ans = dp[idx][lower][upper][noz];
    if(~ans)
        return ans;
    ans = 0;

    int start = (lower ? 0 : l[idx] - '0');
    int end = (upper ? 9 : r[idx] - '0');
    for (int i = start; i <= end; ++i) {
        int new_noz = noz || i;
        ans = max(ans, (new_noz?i:1) * func(idx + 1, lower || i > (l[idx] - '0'),
                                                   upper || i < (r[idx] - '0'),new_noz));
    }
    return ans;
}

string number;
void build(int idx, bool lower, bool upper, bool noz) {
    if(idx == r.size())
        return;

    int ans = func(idx, lower, upper, noz);

    int start = (lower ? 0 : l[idx] - '0');
    int end = (upper ? 9 : r[idx] - '0');
    for (int i = start; i <= end; ++i) {
        int new_noz = noz || i;
        int ch = (new_noz?i:1) * func(idx + 1, lower || i > (l[idx] - '0'),
                                            upper || i < (r[idx] - '0'),new_noz);

        if(ch == ans) {
            number.push_back((char)(i + '0'));
            build(idx + 1, lower || i > (l[idx] - '0'),
                  upper || i < (r[idx] - '0'),new_noz);
            break;
        }
    }
}
void solve(int tc) {

    cin >> l >> r;

    reverse(l.begin(), l.end());
    while (l.size() != r.size()) l.push_back('0');
    reverse(l.begin(), l.end());

    memset(dp, -1, sizeof dp);
    build(0, 0, 0, 0);

    for (int i = 0; i < number.size(); ++i) {
        if(number[i] != '0') {
            cout << number.substr(i);
            return;
        }
    }
}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

### [T: arrays of length n with pairwise coprime elements](https://ideone.com/krHKfe)

Input: `t`, then `n m` per test (m up to 100). The answer is the number of arrays of length `n` over \[1, m\] whose elements are pairwise coprime. Only the values above 1 matter, since 1s can repeat freely. The program sums over `i`, the number of non-1 elements: `C(n, i) * i!` places `i` distinct values in `n` positions, and `func(i - 1, 0, m)` counts the sets of `i` pairwise coprime values in \[2, m\]. That DP scans values from `m` down to 2 and keeps a bitmask of the 15 primes up to 47 already used (`mask[val]` is the prime set of `val`). The primes 53 to 97 have an empty mask, which is why at most 25 non-1 elements are possible and the loop stops at `min(25, n)`. `gen()` precomputes factorials and inverse factorials up to 1e5 for `C(n, k)`.

The memo table is `dp[25][1<<15][101]`; with `#define int ll` that is about 650 MB, which is why the Ideone run ended with a runtime error. Declare `dp` with a 4-byte type (for example `int32_t`, since values stay below 1e9+7) to halve it. The table does not depend on `n`, so it is shared across test cases.

**Complexity:** O(25 \* 2^15 \* 100) states for the DP, then O(min(25, n)) per test.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll

const ll N = 1e5 + 5, mod = 1e9 + 7;

ll factorial[N], inv[N];

ll power(ll a, ll b) {
    if (b <= 0) return 1;
    ll ret = power((a % mod) * (a % mod) % mod, b / 2);
    if (b % 2) ret = (ret % mod) * (a % mod) % mod;
    return ret;
}

ll inverse(ll b) { return power(b, mod - 2); }

ll C(int n, int k) {
    return factorial[n] * inv[n - k] % mod * inv[k] % mod;
}

int mask[101];
vector<int> primes{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47};

void gen() {
    factorial[0] = 1;
    for (int i = 1; i < N; ++i) {
        factorial[i] = i * factorial[i - 1] % mod;
    }

    inv[N - 1] = inverse(factorial[N - 1]);

    for (int i = N - 2; i >= 0; --i) {
        inv[i] = inv[i + 1] * (i + 1) % mod;
    }

    for (int i = 2; i <= 100; ++i) {
        for (int j = 0; j < primes.size(); ++j) {
            if(i % primes[j] == 0)
                mask[i] |= 1<<j;
        }
    }
}

int dp[25][1<<15][101];
int func(int idx, int m, int val) {
    if(idx == -1)
        return 1;

    if(val <= 1)
        return 0;

    if(~dp[idx][m][val])
        return dp[idx][m][val];

    int ch1 = func(idx, m, val - 1);
    int ch2 = 0;

    if((mask[val] & m) == 0)
        ch2 = func(idx - 1, m | mask[val], val - 1);

    return dp[idx][m][val] = (ch1 + ch2) % mod;
}

void solve(int tc) {

    int n, m; cin >> n >> m;

    int ans = 0;
    for (int i = 0; i <= min(25ll, n); ++i) {
        ans += C(n, i) * factorial[i] % mod * func(i - 1, 0, m) % mod;
        ans %= mod;
    }
    cout << ans << '\n';
}

signed main() {

    memset(dp, -1, sizeof dp);
    gen();

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

## Group 9: Dijkstra variants

Seven programs share one skeleton and differ only in `solve()` (and where noted, the `state` struct or `main`). All use the lazy-deletion form: pop the cheapest state, skip it if it is stale (`cost > dist[u]`), relax its edges, push improved states. Complexity for all: O(m log m) time (twice the states for the ticket variant), O(n + m) memory. These snippets were saved on Ideone with the language set to C (gcc), so they failed with "bits/stdc++.h: No such file"; compile them as C++.

Shared skeleton (taken from the first snippet; the `solve()` of each variant goes where marked):

```cpp
#define _USE_MATH_DEFINES
#include <bits/stdc++.h>

using namespace std;

void fileIO(void) {
#ifdef CLION
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
#endif
}
typedef long long ll;
typedef long double ld;

#define endl '\n'
#define all(a)   a.begin(),a.end()
#define all_r(a)   a.rbegin(),a.rend()
#define int ll


const int oo = 1e15;

struct state{
    int d, v;

    bool operator<(const state & other) const{
        return d > other.d;
    }

};

// void solve() { ... }   <- one of the variants below

signed main() {
    ios_base::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    fileIO();
    cout << fixed << setprecision(9);
    int test = 1; //cin>>test;
    while (test--) solve();
}
```

### [Basic Dijkstra from vertex 1](https://www.ideone.com/8ZH8At)

Input: `n m`, then `m` directed edges `u v w`. Prints the distance from vertex 1 to every vertex, with `oo` for unreachable ones.

```cpp
void solve() {
    int n, m; cin >> n >> m;
    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[u].push_back({v, w});
    }

    priority_queue<state> pq;

    vector<int> dist(n + 1, oo);
    pq.push({0, 1});
    dist[1] = 0;

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    for (int i = 1; i <= n; ++i) {
        cout << dist[i] << " ";
    }
}
```

### [Same, with a built-in min-heap](https://www.ideone.com/njUHo0)

Identical algorithm without the `state` struct: the queue holds `array<int, 2>` pairs ordered by `greater<>`, and `oo` is 1e9 (safe only when every distance stays below 1e9). Replace the skeleton's `oo` and delete `state`.

```cpp
const int oo = 1e9;
void solve() {
    int n, m; cin >> n >> m;
    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[u].push_back({v, w});
    }

    priority_queue<array<int, 2>, vector<array<int, 2>>, greater<array<int, 2>>> pq;

    vector<int> dist(n + 1, oo);
    pq.push({0, 1});
    dist[1] = 0;

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    for (int i = 1; i <= n; ++i) {
        cout << dist[i] << " ";
    }
}
```

### [Reverse graph: who can reach the exit in time](https://www.ideone.com/oFfYp2)

The "mice and maze" pattern. Input: the number of tests, then per test `n e t m` (cells, exit, time limit, directed edges) and `m` edges `u v w` meaning `u -> v` costs `w`. Edges are stored reversed (`adj[v]` gets `u`), so one Dijkstra from the exit `e` gives every cell's distance to the exit. The answer is how many cells have `dist <= t`. It prints a blank line after every answer; set `int test = 1; cin >> test;` in `main`.

```cpp
void solve() {
    int n, e, t, m; cin >> n >> e >> t >> m;

    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[v].push_back({u, w});
    }

    priority_queue<state> pq;

    vector<int> dist(n + 1, oo);
    pq.push({0, e});
    dist[e] = 0;

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; ++i) {
        if(dist[i] <= t) ans++;
    }

    cout << ans << endl << endl;
}
```

### [Multi-source version: several exits](https://www.ideone.com/h0Z6CC)

Same reversed graph, but the input also lists `e` exit vertices. All of them start at distance 0 in the queue, which is the standard way to run Dijkstra from many sources at once. Output has a blank line between test cases (not after the last), done in `main`:

```cpp
void solve() {
    int n, e, t, m; cin >> n >> e >> t >> m;

    vector<int> exits(e);
    for (int i = 0; i < e; ++i) {
        cin >> exits[i];
    }

    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[v].push_back({u, w});
    }

    priority_queue<state> pq;

    vector<int> dist(n + 1, oo);
    for(auto node : exits){
        dist[node] = 0;
        pq.push({0, node});
    }

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; ++i) {
        if(dist[i] <= t) ans++;
    }

    cout << ans << endl;
}

signed main() {
    ios_base::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    fileIO();
    cout << fixed << setprecision(9);
    int test = 1, tc = 1; cin>>test;
    while (test--){
        if(tc != 1) cout << endl;
        tc++;
        solve();
    }
}
```

### [Shortest path with reconstruction (iterative)](https://www.ideone.com/oqssrl)

Undirected graph, path from vertex 1 to vertex `n`. A `parent` array records the vertex that last improved each distance. If `n` is unreachable it prints -1; otherwise it walks `parent` from `n` back to 1, reverses, and prints the vertices separated by spaces.

```cpp
void solve() {
    int n, m; cin >> n >> m;
    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }

    priority_queue<state> pq;

    vector<int> dist(n + 1, oo), parent(n + 1, -1);
    pq.push({0, 1});
    dist[1] = 0;
    parent[1] = 1;

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                parent[v] = u;
                pq.push({dist[v], v});
            }
        }
    }

    if(dist[n] == oo){
        cout << -1 << endl;
        return;
    }

    vector<int> path;
    path.push_back(n);
    int u = n;
    while (u != 1){
        u = parent[u];
        path.push_back(u);
    }

    reverse(all(path));
    for(auto x : path) cout << x << " ";
}
```

### [Shortest path with reconstruction (recursive)](https://www.ideone.com/XUAETd)

The same problem with a global `parent` and a recursive `print` that stops at vertex 1 (whose parent stays -1) and prints the vertices on the way back up. It leaves a trailing space after the last vertex. Put `parent` and `print` above `solve()`.

```cpp
vector<int> parent;
void print(int u){
    if(u == -1) return;
    print(parent[u]);
    cout << u << " ";
}

void solve() {
    int n, m; cin >> n >> m;
    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }

    priority_queue<state> pq;

    vector<int> dist(n + 1, oo);

    parent.resize(n + 1, -1);
    pq.push({0, 1});
    dist[1] = 0;

    while (pq.size()){
        auto [cost, u] = pq.top();
        pq.pop();

        if(cost > dist[u]) continue;

        for(auto [v, w] : adj[u]){
            if(dist[u] + w < dist[v]){
                dist[v] = dist[u] + w;
                parent[v] = u;
                pq.push({dist[v], v});
            }
        }
    }

    if(dist[n] == oo){
        cout << -1 << endl;
        return;
    }

    print(n);
}
```

### [One half-price ticket (layered Dijkstra)](https://www.ideone.com/UEEFqs)

The "flight discount" pattern: a directed graph where you may halve (integer division) the cost of at most one edge on the way from 1 to `n`. The state gets a third field `isUsed`, and `dist[v][k]` is the best cost to reach `v` with `k` tickets used. From a state you either pay `w` and keep `isUsed`, or, if no ticket was used yet, pay `w / 2` and move to layer 1. The answer is `min(dist[n][0], dist[n][1])`. Replace the skeleton's `state` with this version:

```cpp
struct state{
    int d, v, isUsed;

    bool operator<(const state & other) const{
        return d > other.d;
    }
};


void solve() {
    int n, m; cin >> n >> m;
    vector<vector<array<int, 2>>> adj(n + 1);
    for(int i = 0; i < m; ++i){
        int u, v, w; cin >> u >> v >> w;
        adj[u].push_back({v, w});
    }

    priority_queue<state> pq;

    vector<vector<int>> dist(n + 1, vector<int>(2, oo));

    pq.push({0, 1, 0});
    dist[1][0] = 0;

    while (pq.size()){
        auto [cost, u, isUsed] = pq.top();
        pq.pop();

        if(cost > dist[u][isUsed]) continue;

        for(auto [v, w] : adj[u]){

            // don't use ticket
            if(dist[u][isUsed] + w < dist[v][isUsed]){
                dist[v][isUsed] = dist[u][isUsed] + w;
                pq.push({dist[v][isUsed], v, isUsed});
            }

            // use ticket
            if(!isUsed && dist[u][0] + w / 2 < dist[v][1]){
                dist[v][1] = dist[u][0] + w / 2;
                pq.push({dist[v][1], v, 1});
            }

        }
    }

    cout << min(dist[n][0], dist[n][1]) << endl;

}
```

## Group 10: DSU with member lists and offline reversed queries

### [DSU with component member lists](https://ideone.com/73eslv)

Union by size plus path compression, with one addition: every component keeps a linked list of its members (`head`, `tail`, `next`), so `get_comp(u)` lists all vertices of u's component in O(size) and merging two lists is O(1) (append the smaller component's list after the larger one's tail). Vertices are 1-indexed. `cc` is the number of components, `merge` returns whether a union actually happened, and `get_size` and `is_connected` are the usual helpers.

**Complexity:** nearly O(1) (inverse Ackermann) per `merge`, `get_leader`, `is_connected`; O(size) for `get_comp`.

```cpp
struct DSU {
    vector<int> parent, sz;
    vector<int> head, tail, next;
    int cc;

    DSU(int n) {
        cc = n;
        parent.assign(n + 1, 0);
        sz.assign(n + 1, 0);
        head.assign(n + 1, 0);
        tail.assign(n + 1, 0);
        next.assign(n + 1, -1);

        for (int i = 1; i <= n; ++i) {
            sz[i] = 1;
            parent[i] = i;
            head[i] = i;
            tail[i] = i;
        }
    }

    int get_leader(int u) {
        if(parent[u] == u)
            return u;
        return parent[u] = get_leader(parent[u]);
    }

    bool is_connected(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);
        return u == v;
    }

    int get_size(int u) {
        u = get_leader(u);
        return sz[u];
    }

    vector<int> get_comp(int u) {
        u = get_leader(u);
        vector<int> nodes;
        nodes.reserve(sz[u]);
        for (int i = head[u]; i != -1 ; i = next[i]) {
            nodes.push_back(i);
        }
        return nodes;
    }

    bool merge(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);

        if(u == v) return 0;

        if(sz[u] < sz[v])
            swap(u, v);

        parent[v] = u;
        sz[u] += sz[v];
        --cc;

        next[tail[u]] = head[v];
        tail[u] = tail[v];

        return 1;
    }
};
```

### [Offline cuts and queries, answered in reverse (full program)](https://ideone.com/VuI1WE)

The classic trick for "delete edges, ask connectivity": run time backwards so each deletion becomes a union. Input: `n m q`, then `m` edges `u v`, then `q` operations, each `ask u v` (are they connected now?) or `cut u v` (remove that edge). The program normalizes every edge to `u < v`, marks the cut edges in a `map`, builds the DSU from the edges that are never cut, then walks the operations from last to first: a `cut` merges its endpoints, an `ask` records `is_connected`. The recorded answers are reversed and printed as `YES` / `NO`. It assumes each edge is cut at most once and edges are distinct. The DSU here also tracks `mn` and `mx` (smallest and largest vertex per component), which this program does not use. On Ideone it ended with `bad_alloc` because stdin was empty, so `n`, `m` and `q` were never read.

**Complexity:** O((m + q) \* alpha(n) + q log m) for the DSU work plus the map lookups.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll

struct DSU {
    vector<int> parent, sz, mn, mx;
    vector<int> head, tail, next;
    int cc;

    DSU(int n) {
        cc = n;
        parent.assign(n + 1, 0);
        sz.assign(n + 1, 0);
        head.assign(n + 1, 0);
        tail.assign(n + 1, 0);
        next.assign(n + 1, -1);
        mn.assign(n + 1, -1);
        mx.assign(n + 1, -1);

        for (int i = 1; i <= n; ++i) {
            sz[i] = 1;
            parent[i] = i;
            head[i] = i;
            tail[i] = i;
            mn[i] = mx[i] = i;
        }
    }

    int get_leader(int u) {
        if(parent[u] == u)
            return u;
        return parent[u] = get_leader(parent[u]);
    }

    bool is_connected(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);
        return u == v;
    }

    int get_size(int u) {
        u = get_leader(u);
        return sz[u];
    }

    vector<int> get_comp(int u) {
        u = get_leader(u);
        vector<int> nodes;
        nodes.reserve(sz[u]);
        for (int i = head[u]; i != -1 ; i = next[i]) {
            nodes.push_back(i);
        }
        return nodes;
    }

    bool merge(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);

        if(u == v) return 0;

        if(sz[u] < sz[v])
            swap(u, v);

        parent[v] = u;
        sz[u] += sz[v];
        mn[u] = min(mn[u], mn[v]);
        mx[u] = max(mx[u], mx[v]);
        --cc;

        next[tail[u]] = head[v];
        tail[u] = tail[v];

        return 1;
    }
};


void solve(int tc) {

    int n, m, q; cin >> n >> m >> q;

    vector<pair<int, int>> ed(m);
    for (int i = 0; i < m; ++i) {
        int u, v; cin >> u >> v;
        if(u > v) swap(u, v);
        ed[i] = {u, v};
    }

    vector<array<int, 3>> Qu(q);
    map<pair<int, int>, bool> cuts;

    for (int i = 0; i < q; ++i) {
        string s; cin >> s;
        int u, v; cin >> u >> v;
        if(u > v) swap(u, v);

        if(s == "ask") {
            Qu[i] = {0, u, v};
        }
        else {
            Qu[i] = {1, u, v};
            cuts[{u, v}] = 1;
        }
    }

    DSU dsu(n);
    for (int i = 0; i < m; ++i) {
        if(cuts[ed[i]]) continue;
        dsu.merge(ed[i].first, ed[i].second);
    }

    vector<bool> ans;
    for (int i = q - 1; i >= 0; --i) {
        if(Qu[i][0])
            dsu.merge(Qu[i][1], Qu[i][2]);
        else
            ans.push_back(dsu.is_connected(Qu[i][1], Qu[i][2]));
    }

    reverse(ans.begin(), ans.end());

    for (int i = 0; i < ans.size(); ++i) {
        cout << (ans[i]?"YES":"NO") << '\n';
    }
}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

## Group 11: DSU with rollback

### [DSU with undo](https://ideone.com/P8IPt3)

A DSU that can undo its last `merge`. It uses union by size but no path compression, because compression changes many parents and cannot be undone cheaply. Each `merge` pushes `{v, parent[v], u, sz[u], cc}` onto a stack (or a sentinel of -1s when the two vertices were already connected, so that every `merge` call has exactly one matching `rollback`). `rollback()` pops the last entry and restores the parent, the size of the new leader and the component count. This is the building block for offline dynamic connectivity (divide and conquer over time) and for Mo's algorithm with rollbacks. It needs `vector`, `stack` and `array`, so use the Setup header.

**Complexity:** `get_leader` is O(log n) thanks to union by size; `merge` O(log n); `rollback` O(1).

```cpp
struct DSU {
    vector<int> parent, sz;
    stack<array<int, 5>> state;
    int cc;

    DSU(int n) {
        cc = n;
        parent.assign(n + 1, 0);
        sz.assign(n + 1, 0);

        for (int i = 1; i <= n; ++i) {
            sz[i] = 1;
            parent[i] = i;
        }
    }

    int get_leader(int u) {
        if(parent[u] == u)
            return u;
        return get_leader(parent[u]);
    }

    bool is_connected(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);
        return u == v;
    }

    int get_size(int u) {
        u = get_leader(u);
        return sz[u];
    }

    bool merge(int u, int v) {
        u = get_leader(u);
        v = get_leader(v);

        if(u == v) {
            state.push({-1, -1, -1, -1, -1});
            return 0;
        }

        if(sz[u] < sz[v])
            swap(u, v);

        state.push({v, parent[v], u, sz[u], cc});
        parent[v] = u;
        sz[u] += sz[v];
        --cc;

        return 1;
    }

    void rollback() {
        if(state.empty())
            return;

        auto tp = state.top();
        state.pop();

        if(tp[0] == -1)
            return;

        parent[tp[0]] = tp[1];
        sz[tp[2]] = tp[3];
        cc = tp[4];
    }
};
```

## Group 12: Euler tour and subtree queries by depth

An Euler tour numbers vertices in DFS entry order, so the subtree of `u` is the contiguous range \[`in[u]`, `out[u]`\]. That turns subtree questions into range questions for the structures in the earlier groups. Both programs use a recursive DFS; on a path-shaped tree with hundreds of thousands of vertices, switch to an iterative DFS or raise the stack limit.

### [Euler tour template (full program)](https://ideone.com/1ayPVk)

Per test case it reads `n` and `n - 1` edges and runs `dfs(1, 1)`. `in[u]` is the entry time, `out[u]` the last entry time inside the subtree, and `flat` holds whatever you push at entry time (here the vertex itself; push the vertex value instead to query sums or minima over subtrees). On Ideone it ended with `bad_alloc` because stdin was empty, so `n` was never read.

**Complexity:** O(n) per test.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;
#define int ll

vector<vector<int>> adj;
vector<int> in, out;
vector<int> flat;
int timer;

void dfs(int u, int p) {
    in[u] = timer++;
    flat.push_back(u); // push what you want to calc
    for(auto &v : adj[u]) {
        if(v == p) continue;
        dfs(v, u);
    }
    out[u] = timer - 1;
}

void solve(int tc) {

    int n; cin >> n;
    adj.assign(n + 1, {});
    in.assign(n + 1, 0);
    out.assign(n + 1, 0);
    flat.clear();
    timer = 0;

    for (int i = 0; i < n - 1; ++i) {
        int u, v; cin >> u >> v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    dfs(1, 1);


}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

### [Palindromic subtree at a given depth (full program)](https://ideone.com/wWsBgc)

The "tree requests" pattern. Input: `n q`, the parent of vertices 2 to `n`, a string with one lowercase letter per vertex, then `q` queries `v h`. Each query asks: can the letters at depth `h` inside the subtree of `v` be rearranged into a palindrome? Depth is 1-based here (`h--` makes the root depth 0). The DFS stores, for each depth, the pairs (entry time, bitmask of the letter) in entry order, and each depth list is turned into prefix XORs of the masks. A query finds the slice of that depth whose entry times lie in \[`in[v]`, `out[v]`\] with two binary searches, XORs the slice's masks to get the parity of every letter, and answers `Yes` when at most one letter has odd parity (`popcount <= 1`). On Ideone it ended with a runtime error because stdin was empty.

**Complexity:** O(n) to build, O(log n) per query.

```cpp
#include <bits/stdc++.h>
using namespace std;

void fastIO(void) {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
}

typedef long long ll;

vector<vector<int>> adj;
vector<int> in, out;
vector<char> vals;
vector<vector<pair<int, int>>> flat;
int timer;

void dfs(int u, int p, int d) {
    in[u] = timer;
    flat[d].push_back({timer++, 1 << (vals[u] - 'a')});
    for(auto &v : adj[u]) {
        if(v == p) continue;
        dfs(v, u, d + 1);
    }
    out[u] = timer - 1;
}

void solve(int tc) {

    int n, q; cin >> n >> q;
    adj.assign(n + 1, {});
    in.assign(n + 1, 0);
    out.assign(n + 1, 0);
    vals.assign(n + 1, 0);
    flat.assign(n, {});
    timer = 0;

    for (int i = 2; i <= n; ++i) {
        int p; cin >> p;
        adj[i].push_back(p);
        adj[p].push_back(i);
    }

    for (int i = 1; i <= n; ++i)
        cin >> vals[i];


    dfs(1, 1, 0);

    for (int i = 0; i < n; ++i) {
        for (int j = 1; j < flat[i].size(); ++j) {
            flat[i][j].second ^= flat[i][j - 1].second;
        }
    }

    while (q--) {
        int v, h; cin >> v >> h;
        h--;

        auto &level = flat[h];

        int l = in[v];
        int r = out[v];

        int idxL = lower_bound(level.begin(), level.end(), make_pair(l, -1)) - level.begin();
        int idxR = upper_bound(level.begin(), level.end(), make_pair(r, (int)1e9)) - level.begin() - 1;
        int xo = ((idxR>=0?level[idxR].second:0) ^ (idxL?level[idxL - 1].second:0));

        cout << (__builtin_popcount(xo) <= 1 ? "Yes" : "No") << '\n';
    }

}

signed main() {

    fastIO();
    cout << setprecision(10) << fixed;
    int t = 1; //cin >> t;

    for (int i = 1; i <= t; ++i)
        solve(i);

    return 0;
}
```

## Index and Ideone run notes

Only 4 of the 35 snippets ran cleanly on Ideone; 30 failed on setup (missing header, wrong language, no `main`, empty input) and one hit a memory limit, so those results say little about correctness.

| Group | Snippet | What it does | Complexity | Ideone result |
| --- | --- | --- | --- | --- |
| 1 | [RXGHnM](https://ideone.com/RXGHnM) | Sparse Table (idempotent ops) | build O(n log n), query O(1) | Compile error: header missing |
| 1 | [2ubVGY](https://ideone.com/2ubVGY) | Fenwick tree: point add, prefix and range sum | O(log n) | Compile error: header missing |
| 2 | [Cn4iDG](https://ideone.com/Cn4iDG) | Fenwick power-of-two size and `lower_bound` descent | O(log n) | Compile error: fragment |
| 2 | [8c2cKT](https://ideone.com/8c2cKT) | Order-statistics multiset on a Fenwick tree | O(log n) | Compile error: header missing |
| 2 | [V35pxR](https://ideone.com/V35pxR) | Coordinate compression | O(n log n) build, O(log n) lookup | Compile error: fragment |
| 3 | [g5PW4Q](https://ideone.com/g5PW4Q) | Segment tree: point set, range sum | O(log n) | Compile error: header missing |
| 3 | [IXAARg](https://ideone.com/IXAARg) | Segment tree: range min and its count (full program) | O(log n) | Runs |
| 3 | [5GJbbA](https://ideone.com/5GJbbA) | Segment tree: maximum subarray sum | O(log n) | Compile error: header missing |
| 3 | [RUwuFL](https://ideone.com/RUwuFL) | Segment tree: bit flip, count ones, k-th one | O(log n) | Compile error: header missing |
| 3 | [RvkWIh](https://ideone.com/RvkWIh) | Segment tree: first index with value >= x | O(log n) | Compile error: header missing |
| 4 | [qn79Bt](https://ideone.com/qn79Bt) | Dynamic segment tree: point add, range sum | O(log C) | Link error: no `main` |
| 4 | [8H8Ny1](https://ideone.com/8H8Ny1) | Merge sort tree: count of values <= k | build O(n log n), query O(log^2 n) | Compile error: header missing |
| 4 | [9r8ZLW](https://ideone.com/9r8ZLW) | Merge sort tree with prefix sums: sum of values <= k | build O(n log n), query O(log^2 n) | Compile error: header missing |
| 4 | [etPDdF](https://ideone.com/etPDdF) | Range-OR tree with point read, plus AND sparse table | O(log n); sparse query O(1) | Compile error: header missing |
| 5 | [PzFNJ7](https://ideone.com/PzFNJ7) | Lazy tree: range add, range sum | O(log n) | Compile error: header missing |
| 5 | [y3GC9F](https://ideone.com/y3GC9F) | Lazy tree: range add, sum of cubes mod 1e9+7 | O(log n) | Compile error: header missing |
| 6 | [LkXvqy](https://ideone.com/LkXvqy) | Lazy tree: add an arithmetic progression, range sum | O(log n) | Compile error: header missing |
| 7 | [PqZJy8](https://ideone.com/PqZJy8) | Digit DP: digit sum divisible by D (fragment) | about len \* D \* 10 | Compile error: globals missing |
| 7 | [SxJHYi](https://ideone.com/SxJHYi) | Digit DP: d-magic numbers that are multiples of m | about len \* m \* 30 | Runtime error: empty input |
| 7 | [0Yst8C](https://ideone.com/0Yst8C) | Digit DP: sum of digits over \[L, R\] | constant per test | Runs |
| 8 | [RkdBOE](https://ideone.com/RkdBOE) | I: minimum clique cover by bitmask DP | O(3^n) | Runs |
| 8 | [mGfRDA](https://ideone.com/mGfRDA) | L: smallest number in \[l, r\] with the largest digit product | about 20 \* 8 \* 10 | Runs |
| 8 | [krHKfe](https://ideone.com/krHKfe) | T: arrays of pairwise coprime elements | O(25 \* 2^15 \* 100) | Runtime error: memory |
| 9 | [8ZH8At](https://www.ideone.com/8ZH8At) | Dijkstra from vertex 1 | O(m log m) | Compile error: saved as C |
| 9 | [njUHo0](https://www.ideone.com/njUHo0) | Dijkstra with a built-in min-heap | O(m log m) | Compile error: saved as C |
| 9 | [oFfYp2](https://www.ideone.com/oFfYp2) | Reverse Dijkstra: count cells within time t | O(m log m) | Compile error: saved as C |
| 9 | [h0Z6CC](https://www.ideone.com/h0Z6CC) | Multi-source reverse Dijkstra | O(m log m) | Compile error: saved as C |
| 9 | [oqssrl](https://www.ideone.com/oqssrl) | Shortest path with reconstruction (iterative) | O(m log m) | Compile error: saved as C |
| 9 | [XUAETd](https://www.ideone.com/XUAETd) | Shortest path with reconstruction (recursive) | O(m log m) | Compile error: saved as C |
| 9 | [UEEFqs](https://www.ideone.com/UEEFqs) | One half-price ticket (layered Dijkstra) | O(m log m) | Compile error: saved as C |
| 10 | [73eslv](https://ideone.com/73eslv) | DSU with component member lists | near O(1) per op | Compile error: header missing |
| 10 | [VuI1WE](https://ideone.com/VuI1WE) | Offline cut and ask queries, answered in reverse | O((m + q) \* alpha(n) + q log m) | Runtime error: empty input |
| 11 | [P8IPt3](https://ideone.com/P8IPt3) | DSU with rollback | O(log n) | Compile error: header missing |
| 12 | [1ayPVk](https://ideone.com/1ayPVk) | Euler tour template | O(n) | Runtime error: empty input |
| 12 | [wWsBgc](https://ideone.com/wWsBgc) | Palindromic subtree letters at a given depth | O(n + q log n) | Runtime error: empty input |

What the results mean and how to fix them:

- **Header missing or fragment:** paste the Setup header above the code. Cn4iDG and V35pxR are pieces to place inside the BIT struct and inside a function.
- **Saved as C:** the seven Dijkstra programs were run as C (gcc), which has no `bits/stdc++.h`. Compile them as C++; use C++17 because of `auto [cost, u]`.
- **Not standalone:** qn79Bt has no `main`, and PqZJy8 needs the globals `L`, `R`, `D` and `mod` plus a `memset` of `dp`.
- **Empty-input runtime errors:** the Ideone stdin box was empty, so `n`, `m` or `q` were never read. Run them with sample input.
- **krHKfe:** the 650 MB `dp` table is the cause; see the fix in Group 8.
- **Not compiled by me:** the code above is transcribed from the fetched pages and was not compiled or run here; the run results are what Ideone showed.

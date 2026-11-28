// Library Search Engine: sort book IDs, then search for a specific ID
// Sorting:   Bubble Sort
// Structure: Binary Search Tree (built from the sorted IDs)
// Searching: BFS, DFS, and Binary Search Tree search

#include <iostream>
#include <vector>
#include <queue>
#include <stack>
using namespace std;

// ---------------- SORTING: Bubble Sort ----------------
// Best case O(n), worst/average case O(n^2)
void bubbleSort(vector<int>& v) {
    int n = v.size();
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (v[j] > v[j + 1]) {
                swap(v[j], v[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;
    }
}

// ---------------- BINARY TREE ----------------
// Each node holds one book ID and has at most two children.
// Rule of a binary SEARCH tree: smaller IDs go left, bigger IDs go right.
struct Node {
    int id;
    Node* left;
    Node* right;
};

// Builds a balanced binary search tree from the SORTED IDs.
// The middle ID becomes the root, the left half becomes the left
// subtree and the right half becomes the right subtree. O(n)
Node* buildTree(const vector<int>& ids, int start, int end) {
    if (start > end) return nullptr;
    int mid = (start + end) / 2;
    Node* node = new Node{ids[mid], nullptr, nullptr};
    node->left = buildTree(ids, start, mid - 1);
    node->right = buildTree(ids, mid + 1, end);
    return node;
}

// Adds one new book ID to the tree in the correct spot. O(log n) when balanced
Node* insert(Node* root, int id) {
    if (root == nullptr) return new Node{id, nullptr, nullptr};
    if (id < root->id) root->left = insert(root->left, id);
    else if (id > root->id) root->right = insert(root->right, id);
    return root;
}

// In-order traversal (left, node, right) prints the IDs in sorted order. O(n)
void printInOrder(Node* root) {
    if (root == nullptr) return;
    printInOrder(root->left);
    cout << " " << root->id;
    printInOrder(root->right);
}

// Prints the tree sideways so you can see its shape (root on the left)
void printTree(Node* root, int depth = 0) {
    if (root == nullptr) return;
    printTree(root->right, depth + 1);
    cout << string(depth * 6, ' ') << root->id << "\n";
    printTree(root->left, depth + 1);
}

// ---------------- SEARCHING: Binary Search Tree ----------------
// At each node, go left if the target is smaller, right if bigger.
// Only follows ONE path down the tree. O(log n) when balanced
bool bstSearch(Node* root, int target, int& visited) {
    visited = 0;
    Node* current = root;
    while (current != nullptr) {
        visited++;
        if (target == current->id) return true;
        if (target < current->id) current = current->left;
        else current = current->right;
    }
    return false;
}

// ---------------- SEARCHING: BFS ----------------
// Checks the tree level by level using a queue. O(V + E)
bool bfsSearch(Node* root, int target, int& visited) {
    visited = 0;
    queue<Node*> q;
    if (root) q.push(root);
    while (!q.empty()) {
        Node* current = q.front();
        q.pop();
        visited++;
        if (current->id == target) return true;
        if (current->left) q.push(current->left);
        if (current->right) q.push(current->right);
    }
    return false;
}

// ---------------- SEARCHING: DFS ----------------
// Goes all the way down one branch before backtracking, using a stack. O(V + E)
bool dfsSearch(Node* root, int target, int& visited) {
    visited = 0;
    stack<Node*> s;
    if (root) s.push(root);
    while (!s.empty()) {
        Node* current = s.top();
        s.pop();
        visited++;
        if (current->id == target) return true;
        if (current->right) s.push(current->right);  // right first so left is explored first
        if (current->left) s.push(current->left);
    }
    return false;
}

int main() {
    vector<int> BookID = {160, 246, 580, 723, 112, 200, 283, 150, 249, 299, 938};

    // Step 1: sort
    bubbleSort(BookID);
    cout << "Sorted book IDs:";
    for (int id : BookID) cout << " " << id;
    cout << "\n";

    // Step 2: build the binary search tree from the sorted IDs
    Node* root = buildTree(BookID, 0, BookID.size() - 1);

    // Step 3: add a new book with insert
    root = insert(root, 400);
    BookID.push_back(400);   // keep the list matching the tree
    bubbleSort(BookID);
    cout << "Added book ID 400 to the tree.\n";

    cout << "\nBinary tree (turn your head left, root is " << root->id << "):\n";
    printTree(root);

    cout << "\nIn-order traversal:";
    printInOrder(root);
    cout << "\n";

    // Step 4: search
    int target;
    cout << "\nEnter a book ID to search for: ";
    cin >> target;

    int bstVisited, bfsVisited, dfsVisited;
    bool foundBST = bstSearch(root, target, bstVisited);
    bool foundBFS = bfsSearch(root, target, bfsVisited);
    bool foundDFS = dfsSearch(root, target, dfsVisited);

    cout << "Binary tree search: " << (foundBST ? "found" : "not found")
         << " (visited " << bstVisited << " books)\n";
    cout << "BFS:                " << (foundBFS ? "found" : "not found")
         << " (visited " << bfsVisited << " books)\n";
    cout << "DFS:                " << (foundDFS ? "found" : "not found")
         << " (visited " << dfsVisited << " books)\n";

    // Step 5: position of the book ID in the sorted list
    int position = -1;
    for (int i = 0; i < (int)BookID.size(); i++) {
        if (BookID[i] == target) {
            position = i;
            break;
        }
    }
    if (position != -1)
        cout << "Position in sorted list: " << position + 1 << "\n";
    else
        cout << "Book ID " << target << " is not in the list.\n";

    return 0;
}

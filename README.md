// Library Search Engine: sort book IDs, then search for a specific ID
// Sorting: Bubble Sort
// Searching: BFS and DFS on a tree built from the sorted IDs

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

// ---------------- Building the tree ----------------
// BFS and DFS search a tree/graph, so we turn the sorted IDs into one.
// The middle ID becomes the root, the left half becomes the left
// branch and the right half becomes the right branch.
struct Node {
    int id;
    Node* left;
    Node* right;
};

Node* buildTree(const vector<int>& ids, int start, int end) {
    if (start > end) return nullptr;
    int mid = (start + end) / 2;
    Node* node = new Node{ids[mid], nullptr, nullptr};
    node->left = buildTree(ids, start, mid - 1);
    node->right = buildTree(ids, mid + 1, end);
    return node;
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

    // Step 2: build the tree from the sorted IDs
    Node* root = buildTree(BookID, 0, BookID.size() - 1);

    // Step 3: search
    int target;
    cout << "Enter a book ID to search for: ";
    cin >> target;

    int bfsVisited, dfsVisited;
    bool foundBFS = bfsSearch(root, target, bfsVisited);
    bool foundDFS = dfsSearch(root, target, dfsVisited);

    cout << "BFS: " << (foundBFS ? "found" : "not found")
         << " (visited " << bfsVisited << " books)\n";
    cout << "DFS: " << (foundDFS ? "found" : "not found")
         << " (visited " << dfsVisited << " books)\n";
         
// step4:position of BookID
  int position = -1;
for (int i = 0; i < (int)BookID.size(); i++) {
    if (BookID[i] == target) { position = i; break; }
}
if (position != -1) cout << "Position in sorted list: " << position +1 << "\n";

    return 0;
}

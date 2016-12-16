## Binary Tree vs. Binary Search Tree

**Binary Tree** - tree with degree 2. A [binary tree](https://en.wikipedia.org/wiki/Binary_tree) is a tree data structure in which each node has at most two children, which are referred to as the left child and the right child.

<img src=https://upload.wikimedia.org/wikipedia/commons/f/f7/Binary_tree.svg width=200 align=middle>

**Binary Search Tree** - [Binary search trees](https://en.wikipedia.org/wiki/Binary_search_tree) keep their keys in sorted order, so that lookup and other operations can use the principle of binary search

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/da/Binary_search_tree.svg/1200px-Binary_search_tree.svg.png" width=200 align=mideel>

## Balanced vs. Unbalanced

#Questions

#### 1. Implement a function to check if a binary tree is balanced. For the purposes of this question, a balancedtree is defined to be a tree such that the heights of the two subtrees of any node never differ by more than one.

가장 먼저 머리 속으로 떠오르는 방법은 각 노드에서 왼쪽과 오른쪽의 깊이를 구해서 차이가 1이 넘지 않으면 balansed tree로 판단하는 것이다.

여기서 어떤 노드에서 깊이는 왼쪽과 오른쪽 둘 중 더 큰 것을 택하는 것으로 정의한다. 

	unsigned int getHeight(struct TreeNode *pNode)
	{
		if (pNode == NULL) {
			return 0; // Base node, depth is 0
		}
		return max(getHeight(pNode->left), getHeight(pNode->right)) + 1;
	}

다음 이 함수를 기반으로 balanced tree인지를 구하는 함수를 구현해 보면,

	bool isBalanced(struct TreeNode *pNode)
	{
		int diff;

		if (pNode == NULL) return true;

		diff = getHeight(pNode->left) - getHeight(pNode->right);
		if (diff > 1 || diff < -1) {
			return false;
		} else {
			return isBalanced(pNode->left) && isBalanced(pNode->right);
		}
	}

여기서 주의할 점은 루트 노드에서 트리가 발란스인 것으로 확인되더라도 내려가면서 각 노드에서 다시 한번 확인해 줘야 한다는 점이다. 이것은 아래 그림에서 처럼 노드1에서는 발란스드 트리로 확인되더라도 실제로 노드3에서 보면 발란스트 트리가 아니기 때문이다.

<img src=https://github.com/CodingBadly/CTCI/blob/master/4%20Trees%20and%20Graphs/GetHeight.jpg height=200>

TODO: 더 빠른 방법은???
     

#### 2. Given a directed graph, design an algorithm to find out whether there isa route between two nodes.

#### 3. Given a sorted (increasing order) array with unique integer elements, write an algorithm to create a binary search tree with minimal height

12/15

#### 4. Given a binary tree, design an algorithm which creates a linked list of all the nodes at each depth (e.g., if you have a tree with depth D, you'll have D linked lists).

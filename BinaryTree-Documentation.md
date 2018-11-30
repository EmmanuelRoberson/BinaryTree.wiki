
| Emmanuel Roberson |
| :---              |
| s188038           |
| Code Design and Data Structures   |

## I. Requirements

1. Description of Problem

    - **Name**: Binary Tree

    - **Problem Statement**: You must create a binary tree class, plus a small application to test your implementation.
    
    - **Problem Specifications**: 
        - Your Binary Tree class must include functions for inserting a new value, finding a value, and removing a value from the tree.
        - You will also need to create a program to visualize and test your binary tree. The program must allow the user to insert and remove values from the tree, and display all values in the tree.

2. Input Information
    - N/A

3. Output Information
    1. An insert button, remove button, and search button are displayed
    2. Each node in the binary tree is displayed
   
4. User Interface Information
    - The user can click on the insert, remove, or search button

## II. Design

1. _System Architecture_

| TreeNode
|:-----------
|+ TreeNode(int)
|+ ~TreeNode
|+ hasLeft(): bool
|+ hasRight(): bool
|+ getData(): int
|+ getLeft(): TreeNode*
|+ getRight(): TreeNode*
|+ setData(int): void
|+ setLeft(TreeNode*): void
|+ setRight(TreeNode*): void
|+ draw(aie::Renderer2D*, int, int,aie::Font*, bool)
|- m_value: int
|- m_left: TreeNode*
|- m_right: TreeNode*

|BinaryTree
|:------------
|+ BinaryTree()
|+ ~BinaryTree()
|+ isEmpty() const: bool
|+ insert(int): void
|+ remove(int): void
|+ find(int): TreeNode*
|+ draw(aie::Renderer2D* renderer, aie::Font*, TreeNode*)
|- findNode(int, TreeNode**, TreeNode**): bool
|- draw(Aie::Renderer2D*, TreeNode*, int, int, int, aie::Font*, TreeNode*)
|- m_pRoot: TreeNode*

| CDDS_BinaryTreesApp
|:-----------
|# m_binaryTree: BinaryTree
|# m_selectedNode: TreNode*
|# m_2dRenderer: aie::Renderer2D:
|# g_systemFont: Font*
|+ startup() override: bool
|+ update(float) override: void
|+ draw() override: void
|+ shutdown() override: void

2. _User Interface GIF_

-   ![User Interface](https://media.giphy.com/media/lpsSmkSWKYhS5X3T6q/giphy.gif)

1. _Object Information_
     - Class
        -  **Name**: TreeNode
            -  Description: Nodes that compose the binary tree
            - Base Class: N/A 
            - **Attributes**:
                - Name: m_value
                    - Description: Holds the data in the node
                    - Type: int
                    - Range of Acceptable Values: any integer value
                - Name: m_left
                    - Description: Pointer pointer to the left TreeNode
                    - Type: TreeNode*
                    - Range of Acceptable Values: Any TreeNode*
                - Name: m_right
                    - Description: Pointer pointer to the rightTreeNode
                    - Type: TreeNode*
                    - Range of Acceptable Values: Any TreeNode*
            - **Operations**:
                - Prototype: TreeNode(int)
                    - Description: Constructor
                    - Pre-Condition: N/A
                    - Post-Condition: m_value, m_left, and m_right are given values
                    - Visibility: Public
                - Prototype: ~TreeNode()
                    - Description: Deconstructor
                    - Pre-Condition: N/A
                    - Post-Condition: The TreeNode is deconstructed
                    - Visibility: Public
                - Prototype: hasLeft()
                    - Description: Returns a bool based on whether the TreeNode has a left
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: A bool is returned
                    - Visibility: Public
                - Prototype: hasRight()
                    - Description: Returns a bool based on whether the TreeNode has a right
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: A bool is returned
                    - Visibility: Public
                - Prototype: getData()
                    - Description: Returns the data inside of the node
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: The data is returned
                    - Visibility: Public
                - Prototype: getLeft()
                    - Description: Returns the pointer pointing to the left node
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: The pointer pointing to the left node is returned
                    - Visibility: Public
                - Prototype: getRight()
                    - Description: Returns the pointer pointing to the left node
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: The pointer pointing to the left node is returned
                    - Visibility: Public
                - Prototype: setData(int)
                    - Description: Sets the data that the node holds
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: m_value is assigned to the value of the argument
                    - Visibility: Public
                - Prototype: setLeft(TreeNode*)
                    - Description: Sets the left node pointer to the argument
                    - Pre-Condition:  An instance of a TreeNode is made
                    - Post-Condition: The left node pointer is set to the argument
                    - Visibility: Public
                - Prototype: setRight(TreeNode*)
                    - Description: Sets the right node pointer to the argument
                    - Pre-Condition: An instance of a TreeNode is made
                    - Post-Condition: The right node pointer is set to the argument
                    - Visibility: Public
                - Prototype: draw(aie::Renderer2D*, int, int,aie::Font*, bool)
                    - Description: Used to display the node
                    - Pre-Condition: N/A
                    - Post-Condition: Node is displayed
                    - Visibility: Public

     - Class
        - **Name**: BinaryTree
            - Description: Contains TreeNodes
            - Base Class: NA
            - **Attributes**:
                - Name: m_pRoot
                    - Description: Points to the root node in the binary tree
                    - Type: TreeNode*
                    - Range of Acceptable Values: any TreeNode*
            - **Operations**:
                - Prototype: BinaryTree()
                    - Description: Constructor
                    - Pre-Condition: N/A
                    - Post-Condition: m_pRoot is set to null
                    - Visibility: Public
                - Prototype: ~BinaryTree()
                    - Description: Deconstructor
                    - Pre-Condition: N/A
                    - Post-Condition: BinaryTree is deconstructed
                    - Visibility:  Public
                - Prototype: isEmpty()
                    - Description: Returns a bool based on whether the BinaryTree is empty
                    - Pre-Condition:  An instance of a BinaryTree is created
                    - Post-Condition: A bool is returned
                    - Visibility:  Public
                - Prototype: insert(int)
                    - Description: Inserts a node into the binary tree
                    - Pre-Condition:  An instance of a BinaryTree is created
                    - Post-Condition: A node is inserted into the binary tree
                    - Visibility:  Public
                - Prototype: remove(int)
                    - Description: Removes a node from the binary tree
                    - Pre-Condition:  An instance of a BinaryTree is created
                    - Post-Condition: A node is removed fromt the binary tree
                    - Visibility:  Public
                - Prototype: find(int)
                    - Description: Finds a node in the binary tree with data that equals the argument
                    - Pre-Condition: An instance of a BinaryTree is created 
                    - Post-Condition: The pointer to the node with the data that equals the argument is returned
                    - Visibility:  Public
                 - Prototype: draw(aie::Renderer2D*, aie::Font*, TreeNode*)
                    - Description: Displays the binary tree
                    - Pre-Condition:  An instance of a BinaryTree is created 
                    - Post-Condition: The binary tree is displayed
                    - Visibility:  Public        
                - Prototype: findNode(int, TreeNode**, TreeNode**)
                    - Description: Returns a bool based on whether the node that contains the int argument is found
                    - Pre-Condition:  An instance of a BinaryTree is created 
                    - Post-Condition: A bool is returned
                    - Visibility: Private
              - Prototype: draw(aie::Renderer2D*, TreeNode*, int, int, int, aie::Font*,)
                    - Description: Displays the binary tree
                    - Pre-Condition: An instance of a BinaryTree is created
                    - Post-Condition: The binary tree is displayed
                    - Visibility: Private
    - Class
        - **Name**: CDDS_BinaryTreesApp
            - Description: Application class for using the bootstrap library
            - Base Class: aie::Application
            - **Attributes**:
                - Name: m_binaryTree
                    - Description: The binary tree that is used to be displayed
                    - Type: BinaryTree
                    - Range of Acceptable Values: any BinaryTree
                - Name: m_selectedNode
                    - Description: Used to display the selected node
                    - Type: TreeNode*
                    - Range of Acceptable Values: any TreeNode*
                - Name: m_2dRenderer
                    - Description: Used to render the shapes, lines, and numbers
                    - Type: aie::Renderer2D*
                    - Range of Acceptable Values: any Renderer2D*
                - Name: g_systemFont
                    - Description: Used to display numbers and letters
                    - Type: aie::Font*
                    - Range of Acceptable Values: any Font*
            - **Operations**:
                 -  Prototype: startup()
                    - Description: The startup for the CDDS application class
                    - Pre-Condition: A CDDS application class is created
                    - Post-Condition: the application is started
                    - Visibility: Public
                 -  Prototype: update(float deltaTime)
                    - Description: Constantly checks for input by the user
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: N/A
                    - Visibility: Public
                 -  Prototype: draw()
                    - Description: Displays the binary tree 
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: The binary tree is displayed
                    - Visibility: Public
                 -  Prototype: shutdown()
                    - Description: shuts down the application
                    - Pre-Condition: an instance of a list is made
                    - Post-Condition: the program is shutdown
                    - Visibility: Public
            
                    
## III Implementation Documentation

**TreeNode.h**
```c++
#include "Renderer2D.h"
#include "Font.h"


class TreeNode
{
public:

	TreeNode(int value);
	~TreeNode();

	bool hasLeft() { return (m_left != nullptr); }
	bool hasRight() { return (m_right != nullptr); }

	int getData() { return m_value; }

	TreeNode* getLeft() { return m_left; }
	TreeNode* getRight() { return m_right; }

	void setData(int value) { m_value = value; }
	void setLeft(TreeNode* node) { m_left = node; }
	void setRight(TreeNode* node) {m_right = node; }

	void draw(aie::Renderer2D*, int x, int y,aie::Font* g_systemFont, bool selected = false);

private:

	int m_value;

	TreeNode* m_left;
	TreeNode* m_right;

};
```
**TreeNode.cpp**
```c++
#include "TreeNode.h"
#include <iostream>


extern aie::Font* g_systemFont;

TreeNode::TreeNode(int value)
{
	m_value = value;
	m_left = nullptr;
	m_right = nullptr;
}

TreeNode::~TreeNode()
{
}

void TreeNode::draw(aie::Renderer2D* renderer, int x, int y, aie::Font* g_systemFont, bool selected)
{
	static char buffer[10];

	sprintf(buffer, "%d", m_value);
	renderer->setRenderColour(1, 1, 0);
	renderer->drawCircle(x, y, 30);
	if (selected == true)
		renderer->setRenderColour(.5, .5, 0);
	else
		renderer->setRenderColour(0, 0, 0);
	renderer->drawCircle(x, y, 28);
	renderer->setRenderColour(1, 1, 1);
	renderer->drawText(g_systemFont, buffer, x - 12, y - 10);
}
```
**BinaryTree.h**
```c++
#include "TreeNode.h"

class BinaryTree
{

	struct Node;

public:

	BinaryTree();
	~BinaryTree();

	bool isEmpty() const;

	void insert(int a_nValue);
	void remove(int a_nValue);

	TreeNode* find(int a_nValue);

	void draw(aie::Renderer2D* renderer, aie::Font* g_systemFont, TreeNode* selected = nullptr);

private:

	//Find the node with the specified value
	bool findNode(int a_nSearchValue, TreeNode** ppOutNode,
										TreeNode** ppOutParent);

	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y,
				int horizontalSpacing, aie::Font* g_systemFont,TreeNode* selected = nullptr);

	//The root node of the tree
	TreeNode* m_pRoot;

};
```
**BinaryTree.cpp**
```c++
#include "BinaryTree.h"

BinaryTree::BinaryTree()
{
	m_pRoot = nullptr;
}

BinaryTree::~BinaryTree()
{
}

bool BinaryTree::isEmpty() const
{
	return (m_pRoot == nullptr);
}

void BinaryTree::insert(int a_nValue)
{
	TreeNode* temp;
	TreeNode* curr;
	TreeNode* parent;

	if (isEmpty())
		m_pRoot = new TreeNode(a_nValue);
	else
	{
		temp = new TreeNode(a_nValue);
		curr = m_pRoot;

		while (curr != nullptr)
		{
			if (a_nValue > curr->getData())
			{
				parent = curr;
				curr = curr->getRight();
			}
			else if (a_nValue < curr->getData())
			{
				parent = curr;
				curr = curr->getLeft();
			}
			else if (curr->getData() == a_nValue)
				return;
		}

		if (a_nValue < parent->getData())
			parent->setLeft(temp);
		else if (a_nValue > parent->getData())
			parent->setRight(temp);

	}
}

void BinaryTree::remove(int a_nValue)
{
	TreeNode* curr = m_pRoot;
	TreeNode* parent = m_pRoot;

	TreeNode** ppOut = &curr;
	TreeNode** ppParent = &parent;
	

	if (findNode(a_nValue, ppOut, ppParent))
	{
		if (curr->hasRight())
		{
			TreeNode* iterCurr = (*ppOut);
			TreeNode* iterParent = (*ppParent);

			// the next if and while statements are the ' go right, then B-line'

			//moves curr right if it has one
			if (iterCurr->hasRight())
			{
				iterParent = iterCurr;
				iterCurr = iterCurr->getRight();
			}

			//moves it all the way left, and keeps parent trailing
			//also works if it doesnt have a left problem
			while (iterCurr->hasLeft())
			{
				iterParent = iterCurr;
				iterCurr = iterCurr->getLeft();
			}

			//copies value from minimum node to current node
			curr->setData(iterCurr->getData());

			if (iterParent->getLeft() == iterCurr)
			{
				//sets the minimum's right to minimum's parent's left
				iterParent->setLeft(iterCurr->getRight());
			}
			else if (iterParent->getRight() == iterCurr)
			{
				//sets the minimum's right to minimum's parent's right
				iterParent->setRight(iterCurr->getRight());
			}

			delete iterCurr;
		}
		else
		{
			//if we are deleting the parent's left child
			if (parent->getLeft() == curr)
			{
				//sets curr's left to parent's left
				parent->setLeft(curr->getLeft());
			}
			else if (parent->getRight() == curr)
			{
				//sets curr's left to parent's right
				parent->setRight(curr->getLeft());
			}
			else if (m_pRoot == curr)
				m_pRoot = curr->getLeft();

			delete curr;
		}
	}
}

TreeNode * BinaryTree::find(int a_nValue)
{
	TreeNode* curr = m_pRoot;

	while (curr != nullptr)
	{
		if (curr->getData() > a_nValue)
		{
			if (curr->hasLeft())
				curr = curr->getLeft();
			else
				//if no value is found, then return the root
				return m_pRoot;
		}
		else if (curr->getData() < a_nValue)
		{
			if (curr->hasRight())
				curr = curr->getRight();
			else
				//if no value is found, then return the root
				return m_pRoot;
		}

		if (curr->getData() == a_nValue)
		{
			return curr;
		}
	}


}

void BinaryTree::draw(aie::Renderer2D* renderer, aie::Font* g_systemFont,TreeNode* selected)
{

	draw(renderer, m_pRoot, 640, 680, 640,  g_systemFont, selected);

}

bool BinaryTree::findNode(int a_nSearchValue, TreeNode ** ppOutNode, TreeNode ** ppOutParent)
{
	//TreeNode* curr = m_pRoot;
	//TreeNode* parent = curr;

	//ppOutNode = &curr;
	//ppOutParent = &parent;

	while (*ppOutNode != nullptr)
	{
		if ((*ppOutNode)->getData() < a_nSearchValue)
		{
			//checks to see if it is a dead end
			if ((*ppOutNode)->hasRight())
			{
				*ppOutParent = *ppOutNode;
				*ppOutNode = (*ppOutNode)->getRight();
			}
			else
				return false;
		}
		else if ((*ppOutNode)->getData() > a_nSearchValue)
		{
			//checks to see if it is a dead end
			if ((*ppOutNode)->hasLeft())
			{
				*ppOutParent = *ppOutNode;
				*ppOutNode = (*ppOutNode)->getLeft();
			}
			else
				return false;
		}
		else if ((*ppOutNode)->getData() == a_nSearchValue)
		{
			return true;
		}
	}

	return false;

}

void BinaryTree::draw(aie::Renderer2D * renderer, TreeNode * pNode, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode * selected)
{

	horizontalSpacing /= 2;

	if (pNode)
	{
		if (pNode->hasLeft())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);
			draw(renderer, pNode->getLeft(), x - horizontalSpacing,
					y - 80, horizontalSpacing, g_systemFont,selected);
		}

		if (pNode->hasRight())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);
			draw(renderer, pNode->getRight(), x + horizontalSpacing,
					y - 80, horizontalSpacing, g_systemFont, selected);
		}

		pNode->draw(renderer, x, y, g_systemFont , (selected == pNode));
	}

}
```
**CDDS_BinaryTreesApp.h**
```c++
#include "BinaryTree.h"
#include "Application.h"
#include "Font.h"

class CDDS_BinaryTreesApp : public aie::Application
{
protected:

	BinaryTree			m_binaryTree;
	TreeNode*			m_selectedNode;

	aie::Renderer2D*	m_2dRenderer;
	aie::Font*			g_systemFont;

public:

	bool startup() override;

	void update(float deltaTime) override;

	void draw() override;

	void shutdown() override;

};
```

**CDDS_BinaryTreesApp.cpp**
```c++
#include "CDDS_BinaryTreesApp.h"
#include "Input.h"
#include "imgui.h"

aie::Font* g_systemFont = nullptr;

bool CDDS_BinaryTreesApp::startup()
{
	m_2dRenderer = new aie::Renderer2D();
	g_systemFont = new aie::Font("./font/consolas.ttf", 32);
	return true;
}

void CDDS_BinaryTreesApp::update(float deltaTime)
{
	aie::Input* input = aie::Input::getInstance();

	static int value = 0;
	ImGui::InputInt("Value", &value);

	if (ImGui::Button("Insert", ImVec2(50, 0)))
	{
		m_binaryTree.insert(value);
		m_selectedNode = m_binaryTree.find(value);
	}

	if (ImGui::Button("Remove", ImVec2(50, 0)))
	{
		m_binaryTree.remove(value);
	}

	if (ImGui::Button("Find", ImVec2(50, 0)))
	{
		m_selectedNode = m_binaryTree.find(value);
	}

	//exit application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
	{
		quit();
	}
}

void CDDS_BinaryTreesApp::draw()
{
	// wipe the screen to the background color
	clearScreen();

	// begin drawing sprites
	m_2dRenderer->begin();

	// draw your stuff here!
	m_binaryTree.draw(m_2dRenderer, g_systemFont, m_selectedNode);

	//output some text
	m_2dRenderer->drawText(g_systemFont, "Press ESC to quit", 0, 0);

	//done drawing sprites
	m_2dRenderer->end();

}

void CDDS_BinaryTreesApp::shutdown()
{
	delete m_2dRenderer;
}
```
**main.cpp**
```c++
#include "CDDS_BinaryTreesApp.h"

int main() {
	
	// allocation
	auto app = new CDDS_BinaryTreesApp();

	// initialise and loop
	app->run("AIE", 1280, 720, false);

	// deallocation
	delete app;

	return 0;
}
```
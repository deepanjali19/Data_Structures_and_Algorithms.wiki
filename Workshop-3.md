# **Singly Linked List**

## push_front()

```cpp 
template <typename T>
void SList<T>::push_front(const T& data){
	Node* curr = new Node(data,front_);
	if(front_==NULL){
		back_=curr;
	}
	front_=curr;
}
```
Let n represent a node.

Let T(n) represent the number of operations needed to push n in front of the list.

There are 5 operations in the function for a call.

Therefore,	

T(n) = 5

Thus, the dominating term is 5.

Therefore, **T(n) is O(1)**.

## push_back()

```cpp
template <typename T>
void SList<T>::push_back(const T& data){
	Node* curr = new Node(data);
	if(front_==NULL){   
                front_=curr;
		back_=curr;   
        }
	else{
        	back_->next_=curr;
		back_=curr;
	}
}
```
Let n represent a node.

Let T(n) represent the number of operations needed to push n at the back of list.

There are 7 operations in the function for a call.

Therefore,

T(n) = 7

Thus, the dominating term is 7.

Therefore, **T(n) is O(1)**.

## pop_front()

```cpp
template <typename T>
void SList<T>::pop_front(){
	if(front_!=NULL){
		Node* curr = front_;
		if(front_!=back_){
			front_=front_->next_;
		}
		else{
			front_=NULL;
			back_=NULL;
		}
	delete curr;
	}
}
```
Let n represent a node.

Let T(n) represent the number of operations needed to pop n from the front of the list.

There are 8 operations in the function for a call.

Therefore,

T(n) = 8

Thus, the dominating term is 8.

Therefore, **T(n) is O(1)**.

## pop_back()

```cpp
template <typename T>
void SList<T>::pop_back(){
	if(front_!=NULL){
		if(front_ !=back_){   
                	Node* curr = front_;
			while(curr->next_!=back_){
                		curr=curr->next_;
			}  
			curr->next_=NULL;
       			delete back_;
			back_=curr;
		}
        	else{
			delete back_;
                	front_=NULL;
                	back_=NULL;
        	}
	}
}
```
Let n represent a node.

Let T(n) represent the number of operations needed to pop n from the back of the list.

1 time operations: 10

Operations running each time with loop: 2

Therefore,	

T(n) = 2n - 10

Thus, the dominating term is 2n.

Therefore, **T(n) is O(n)**.
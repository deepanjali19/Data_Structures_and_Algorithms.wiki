# Part A

Note:

T(n) for search(key) is **O(n)**.

T(n) for sort() is **O(n<sup>2</sup>)**.

T(n) for grow() is **O(n)**.

## Update

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::update(const string& key, const TYPE& value){
	int idx=search(key);
	if(idx==-1){
		if(size_ == max_){
			grow();
		}
		records_[size_++]=new Record(key,value);
		sort();
	}
	else{
		records_[idx]->data_=value;
	}
	return true;
}
```

Let n represent the key to be updated.

Let T(n) represent the number of operations needed to update n.

### update() - if item does not exists so you need to add it as a new record with grow()

There are 9 operations performed 1 time where 3 operations are search(), grow() and sort().

So, we add the run time of these functions as 1 operation each.

Therefore,

T(n) = 6 + O(n) + O(n<sup>2</sup>) + O(n)
     = 6 + 2 O(n) + O(n<sup>2</sup>)

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

### update() - if item does not exists so you need to add it as a new record, without grow()

There are 8 operations performed 1 time where 2 operations are search() and sort().

So, we add the run time of these functions as 1 operation each.

Therefore,

T(n) = 6 + O(n) + O(n<sup>2</sup>)

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

### update() - if item does exists and you are just modifying what is there

There are 5 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 4 + O(n)

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

## Find

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::find(const string& key, TYPE& value){
	int idx=search(key);
	if(idx==-1)
		return false;
	else{
		value=records_[idx]->data_;
		return true;
	}
}
```

Let n represent the key to be found.

Let T(n) represent the number of operations needed to find n.

### find() - if item is there

There are 5 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 4 + O(n)

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

### find() - if item is not there

There are 4 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 3 + O(n)

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

## Remove

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::remove(const string& key){
	int idx=search(key);
	if(idx!=-1){
		delete records_[idx];
		for(int i=idx;i<size_-1;i++){
			records_[i]=records_[i+1];
		}
		size_--;
		return true;
	}
	else{
		return false;
	}
}
```

Let n represent size of the array from where the key is removed.

Let T(n) represent the number of operations needed to remove n.

### remove() - if item is there

There are 7 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

There are 5 operations performed (n-1) times.

Therefore,

T(n) = 6 + O(n) + 5(n-1)
     = 1 + O(n) + 5n 

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

### remove() - if item is not there

There are 4 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 3 + O(n)

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

## Copy constructor

```cpp
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(const SimpleTable<TYPE>& other){
	records_=new Record*[other.max_];
	max_=other.max_;
	size_=0;
	for(int i=0;i<other.size_;i++){
		update(other.records_[i]->key_,other.records_[i]->data_);
	}
}
```

Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 5 operations performed 1 time. 

There are 3 operations performed n times where 1 function is update().

So, we add the run time of update as O(n) because it will always update and never add.

Therefore,

T(n) = 5 + n*(2 + O(n))
     = 5 + 2n + n*O(n)
     = 5 + 2n + n<sup>2</sup>

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

## Assignment operator

```cpp
template <class TYPE>
const SimpleTable<TYPE>& SimpleTable<TYPE>::operator=(const SimpleTable<TYPE>& other){
	if(this!=&other){
		if(records_){
			int sz=size_;
			for(int i=0;i<sz;i++){
				remove(records_[0]->key_);
			}
			delete [] records_;
		}
		records_=new Record*[other.max_];
		max_=other.max_;
		size_=0;
		for(int i=0;i<other.size_;i++){
			update(other.records_[i]->key_,other.records_[i]->data_);
		}

	}
	return *this;
}
```

Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 11 operations performed 1 time. 

There are 3 operations performed n times where 1 function is remove().

There are 3 operations performed n times where 1 function is update().

So, we add their run time as 1 operation each.

Run time of update will be O(n) because it will always update and never add.

Therefore,

T(n) = 11 + n*(2 + O(n)) + n*(2 + O(n))
     = 11 + 2n + n<sup>2</sup> + 2n + n<sup>2</sup>
     = 11 + 4n + 2n<sup>2</sup>

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

## Destructor

```cpp
template <class TYPE>
SimpleTable<TYPE>::~SimpleTable(){
	if(records_){
		int sz=size_;
		for(int i=0;i<sz;i++){
			remove(records_[0]->key_);
		}
		delete [] records_;
	}
}
```

Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 4 operations performed 1 time. 

There are 3 operations performed n times where 1 function is remove().

So, we add the run time of remove as 1 operation each.

Therefore,

T(n) = 4 + n*(2 + O(n))
     = 4 + 2n + O(n<sup>2</sup>)

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

# Part B

Note:

T(n) for search(key) is **O(log n)**.

T(n) for grow() is **O(n)**.

## Update

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::update(const string& key, const TYPE& value) {
        int idx = search(key);
        if (idx == -1) {
                if (size_ == max_) {
                        grow();
                }

//finding the correct index to add new record so that all records remain sorted

                int i=numRecords();
                while(i>0 && key < records_[i-1]->key_){
                        records_[i]=records_[i-1];
                        i--;
                }
                records_[i]=new Record(key,value);
                size_++;
        }
        else {
                records_[idx]->data_ = value;
        }
        return true;
}
```

Let n represent the key to be updated.

Let T(n) represent the number of operations needed to update n.

### update() - if item does not exists so you need to add it as a new record with grow()

There are 9 operations performed 1 time which includes grow() and search().

So, we add the run time of these functions as 1 operation each.

There are 7 operations performed n time.

Therefore,

T(n) = 7 + O(n) + O(log n) + 7n

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

### update() - if item does not exists so you need to add it as a new record, without grow()

There are 8 operations performed 1 time which includes search().

There are 7 operations performed n time.

Therefore,

T(n) = 7 + O(log n) + 7n

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

### update() - if item does exists and you are just modifying what is there

There are 5 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 4 + O(log n)

Hence, the dominating term is O(log n).

Therefore, **T(n) is O(log n)**.

## Find

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::find(const string& key, TYPE& value) {
        int idx = search(key);
        if (idx == -1)
                return false;
        else {
                value = records_[idx]->data_;
                return true;
        }
}
```

Let n represent the key to be found.

Let T(n) represent the number of operations needed to find n.

### find() - if item is there

There are 5 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 4 + O(log n)

Hence, the dominating term is O(log n).

Therefore, **T(n) is O(log n)**.

### find() - if item is not there

There are 4 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 3 + O(log n)

Hence, the dominating term is O(log n).

Therefore, **T(n) is O(log n)**.

## Remove

```cpp
template <class TYPE>
bool SimpleTable<TYPE>::remove(const string& key) {
        int idx = search(key);
        bool keyRemoved=false;
        if (idx != -1 && !keyRemoved ) {
                delete records_[idx];
                for (int i = idx; i<numRecords() - 1; i++) {
                        records_[i] = records_[i + 1];
                }
                size_--;
                keyRemoved = true;
        }
        return keyRemoved;
} 
```

Let n represent size of the array from where the key is removed.

Let T(n) represent the number of operations needed to remove n.

### remove() - if item is there

There are 11 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

There are 5 operations performed (n-1) times.

Therefore,

T(n) = 10 + O(log n) + 5(n-1)
     = 5 + O(log n) + 5n 

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

### remove() - if item is not there

There are 6 operations performed 1 time where 1 operation is search().

So, we add the run time of this function as 1 operation each.

Therefore,

T(n) = 5 + O(log n)

Hence, the dominating term is O(log n).

Therefore, **T(n) is O(log n)**.

## Copy constructor

```cpp
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(const SimpleTable<TYPE>& other) {
        max_ = other.max_;
        size_ = other.size_;
        records_ = new Record*[other.max_];
        for (int i = 0; i < other.size_; i++) {
                records_[i]=new Record(*other.records_[i]);
        }
}
```

Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 5 operations performed 1 time. 

There are 3 operations performed n times.

Therefore,

T(n) = 5 + 3n

Hence, the dominating term is O(n).

Therefore, **T(n) is O(n)**.

## Assignment operator

```cpp
template <class TYPE>
const SimpleTable<TYPE>& SimpleTable<TYPE>::operator=(const SimpleTable<TYPE>& other) {
        if (this != &other) {
                if (records_) {
                        for (int i = 0; i<numRecords(); i++) {
                                remove(records_[0]->key_);
                        }
                        delete[] records_;
                }
                records_ = new Record*[other.max_];
                max_ = other.max_;
                size_ = 0;
                for (int i = 0; i<other.size_; i++) {
                        update(other.records_[i]->key_, other.records_[i]->data_);
                }

        }
        return *this;
}
```
Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 10 operations performed 1 time. 

There are 3 operations performed n times where 1 function is remove().

There are 3 operations performed n times where 1 function is update().

So, we add their run time as 1 operation each.

Run time of update will be O(n) because it will always update and never add.

Therefore,

T(n) = 10 + n*(2 + O(n)) + n*(2 + O(n))
     = 10 + 2n + n*<sup>2</sup> + 2n + n<sup>2</sup>
     = 10 + 4n + 2n<sup>2</sup>

Hence, the dominating term is O(n<sup>2</sup>).

Therefore, **T(n) is O(n<sup>2</sup>)**.

## Destructor

```cpp
template <class TYPE>
SimpleTable<TYPE>::~SimpleTable() {
        if (records_) 
                delete[] records_;
}
```

Let n represent size of the array.

Let T(n) represent the number of operations needed.

There are 2 operations performed 1 time. 

Therefore,

T(n) = 2

Hence, the dominating term is O(1).

Therefore, **T(n) is O(1)**.

# Part D

https://docs.google.com/spreadsheets/d/1F9pCW8RJlDZgBHEEMdXBvSp-GHry_ITZsSVJ40EQ6_U/edit?usp=sharing
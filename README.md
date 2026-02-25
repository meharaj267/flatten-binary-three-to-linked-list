# flatten-binary-three-to-linked-list
def connect(arr):     for i in range(len(arr) - 1):         arr[i].left = None         arr[i].right = arr[i + 1]

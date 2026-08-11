# Linked-List-Cycle
class ListNode:
    def __init__(self,x):
        self.val=x
        self.next=None
def hasCycle(head):
    slow=head
    fast=head
    while fast and fast.next:
        slow=slow.next
        fast=fast.next.next
        if slow==fast:
            return True
    return False
a=list(map(int,input("Enter elements:").split()))
pos=int(input("Enter cycle position:"))
nodes=[ListNode(x) for x in a]
for i in range(len(nodes)-1):
    nodes[i].next=nodes[i+1]
if pos!=-1:
    nodes[-1].next=nodes[pos]
print(hasCycle(nodes[0]))

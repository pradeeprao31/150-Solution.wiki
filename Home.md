## Welcome to the 150-Solution wiki!
 ### There are n children standing in a line. Each child is assigned a rating value given in the integer array ratings.


### You are giving candies to these children subjected to the following requirements:

- Each child must have at least one candy.
- Children with a higher rating get more candies than their neighbors.

### Return the minimum number of candies you need to have to distribute the candies to the children.

# Solutino
class Solution {
    public int candy(int[] ratings) {

        int[] ans= new int[ratings.length];
        Arrays.fill(ans,1);
        for(int i=1; i<ratings.length; i++){
            if(ratings[i]>ratings[i-1]){
                ans[i]=ans[i-1]+1;
            }
        }
}
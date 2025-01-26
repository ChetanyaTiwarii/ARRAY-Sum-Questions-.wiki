# TWO SUM...
## CODE IN JAVA...

import java.util.HashMap;

public class Solution {
    public int[] twoSum(int[] nums, int target) {
        // Initialize a HashMap to store the number and its index
        HashMap<Integer, Integer> numMap = new HashMap<>();
        
        // Loop through the list of numbers
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            
            // If the complement is already in the HashMap, return the pair of indices
            if (numMap.containsKey(complement)) {
                return new int[] { numMap.get(complement), i };
            }
            
            // Otherwise, store the current number and its index in the HashMap
            numMap.put(nums[i], i);
        }
        
        // If no solution is found (though the problem guarantees one solution)
        return new int[] {};
    }
}

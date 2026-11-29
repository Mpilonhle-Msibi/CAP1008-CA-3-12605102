int* smallerNumbersThanCurrent(int* nums, int numsSize, int* returnSize) {
    *returnSize = numsSize;
    int* result = malloc(numsSize * sizeof(int));

    for (int i = 0; i < numsSize; i++) {
        result[i] = 0;
        for (int j = 0; j < numsSize; j++) {
            if (nums[j] < nums[i]) {
                result[i]++;
            }
        }
    }

    return result;
} 

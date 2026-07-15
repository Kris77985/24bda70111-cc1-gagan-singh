# 24bda70111-cc1-gagan-singh
#include <vector>
#include <unordered_set>

class Solution {
public:
    bool containsNearbyDuplicate(std::vector<int>& nums, int k) {
        std::unordered_set<int> set;

        for (int i = 0; i < nums.size(); ++i) {
            if (i > k) {
                set.erase(nums[i - k - 1]);
            }

            if (set.count(nums[i])) {
                return true;
            }

            set.insert(nums[i]);
        }

        return false;
    }
};

# leetcode-125
class Solution {
    public boolean isPalindrome(String s) {

        String clean = "";

        // Step 1: String ko lowercase karo
        s = s.toLowerCase();

        // Step 2: Sirf letters aur digits rakho
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);

            if (Character.isLetterOrDigit(ch)) {
                clean = clean + ch;
            }
        }

        // Step 3: Reverse String banao
        String rev = "";

        for (int i = clean.length() - 1; i >= 0; i--) {
            rev = rev + clean.charAt(i);
        }

        // Step 4: Compare karo
        return clean.equals(rev);
    }
}

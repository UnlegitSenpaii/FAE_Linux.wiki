# Requirements
Before starting, make sure the following points apply:
- Ghidra Version: >= 11 (Support for DWARF Debug Symbols)
- Basic understanding of Ghidra and assembly.

# Patterns

### `SteamContext::unlockAchievementsThatAreOnSteamButArentActivatedLocally`
### `SteamContext::updateAchievementStatsFromSteam`

The following instructions apply to both functions.

1. Open the relevant function in the function tree.
2. Look for a `for` loop that starts at `global + 0x150` and ends at `(global + 0x150)[1]`. (0x150 changed to 0x160 a while ago)
3. Double-check that the loop only iterates and checks for null values. If it performs any additional actions, modifying it might break functionality.  

   The loop should resemble the following: <br> 
   ![grafik](https://github.com/user-attachments/assets/7b29e728-50dd-494c-bfcf-da05296a77ed)

7. Follow the steps in [Getting a Pattern](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#getting-a-pattern).

---

### `AchievementGui::updateModdedLabel`

1. Locate the function in the function tree.
2. Find the `JNZ` instruction, we plan to change this to a `JMP`.<br>
   Verify that both the `if` statement and the `while` loop point to the same `JNZ` instruction in the assembly view.<br> 
   ![grafik](https://github.com/user-attachments/assets/46b9cfd5-06ce-4597-8e74-7abe34dfaadd)
    
   ![grafik](https://github.com/user-attachments/assets/4388c090-e693-4a22-b9b5-a922024d8760)

3. Follow the steps in [Getting a Pattern](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#getting-a-pattern).

---

### `SteamContext::setStat`
### `SteamContext::unlockAchievement`
1. Locate the function in the function tree.
2. Find the `JZ` Instruction by highlighting the `if` statement and checking the assembly view.
   ![grafik](https://github.com/user-attachments/assets/54092f60-3bf1-41b1-8d34-e7371c6198bb)

3. Follow the steps in [Getting a Pattern](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#getting-a-pattern). Ensure the pattern matches both functions. If it doesn't, use placeholders where applicable. If placeholders still don't work, split them into separate patterns.  

---

### `AchievementGui::allowed`

1. Select the entire `if` statement and note both `JZ` instructions since we will be patching both of them.  
   ![grafik](https://github.com/user-attachments/assets/711938d1-637e-443a-99c8-e940836193f4)
   ![grafik](https://github.com/user-attachments/assets/7a6fd565-aa6b-4046-8589-5f38e4b24d4b)

   Note: One of these might be related to the _console command used_ check and unnecessary.  

3. Follow the steps in [Getting a Pattern](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#getting-a-pattern).

---

### `PlayerData::PlayerData`

1. Look for references to the string `"achievements.dat"`. Locate the one associated with `PlayerData`.

2. In the assembly view, identify the `MOV` instruction related to this reference.  

3. Following the `MOV`, locate the `CMOVNZ` instruction. This likely implements the following logic:  
   ```cpp
   std::string achievementSaveFile = "achievements.dat";
   if (!isVanilla())
       achievementSaveFile = "achievements-modded.dat";
   ```

4. We plan to modify the logic as follows:  
   ```cpp
   std::string achievementSaveFile = "achievements.dat";
   if (isVanilla())
       achievementSaveFile = "achievements-modded.dat";
   ```

   This swaps the conditional behavior.  
   _Note: This approach is not ideal, but it is what it is._

5. Identify the corresponding pattern in the assembly view. Ignore the `48 0f` prefix.  
   ![grafik](https://github.com/user-attachments/assets/60768c49-5725-4844-9755-60209a2db421)

6. Follow the steps in [Getting a Pattern](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#getting-a-pattern). **Use placeholders, as this pattern is prone to frequent changes with updates.**

---

## Getting a Pattern

1. Click on the relevant instruction (e.g., `for`). This will highlight a corresponding line in the assembly view. 
 ![grafik](https://github.com/user-attachments/assets/7b29e728-50dd-494c-bfcf-da05296a77ed)
2. Verify that it’s the required instruction. (e.g., `JZ`)
3. The highlighted pattern is the memory pattern we want to copy:  
   ![grafik](https://github.com/user-attachments/assets/1d917bd7-2c49-46cb-8568-6fe2f28ef261)

4. Copy the relevant pattern and search the program memory to ensure it only points to the intended location (e.g., the `for` loop).  
5. Follow the [Pattern Guidelines](https://github.com/UnlegitSenpaii/FAE_Linux/wiki/Finding-the-currently-used-patterns-in-ghidra#pattern-guidelines).

---

## Pattern Guidelines

1. Patterns should be as short as possible while uniquely identifying the required memory address.
2. Replace variable bytes (e.g., addresses, offsets, or values that change between updates) with placeholders.  

### How to Identify Placeholder Locations
- Look for bytes or values that change across versions. Common candidates include:
  - Dynamic memory addresses.
  - Compiler-generated offsets.
  - Unpredictable constants.
- Use `?` as placeholders for bytes you suspect will vary. For example:  
  Original: `48 8B 05 34 12 00 00`  
  With placeholder: `48 8B 05 ? ? ? ?`

3. **Test**: Ensure the pattern still matches after adding placeholders and remains unique to the desired location. Sometimes Ghidra gets a little confused, if there are too many placeholders.

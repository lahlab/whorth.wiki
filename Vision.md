# WHORTH, vision and FORTH
WHORTH is inspired by FORTH. mainly early FORTH - think FORTH79 and earlier (I'm old enough). But it also try to bring new stuff to the table and are different enough that code compability with standard FORTH is not a meaningful target. Still try to avoid using standard FORTH names for something different without good reason (avoiding unnecessary confusion is a good thing). Here follow some of the visions of WHORTH:

1. **[[Trains]]:** WHORTH have a slightly different word parsing. For more readability and easier and cleaner integration of different features. See [separate page](Trains).

2. **Duck typing:** WHORTH use duck typing. Currently Pythons right of but is planed to keep something similar implemented in more efficient ways. Manly duck typing should be a thing for the text interpreter / compiler - compiled words should have concrete types. That means adding mechanism for word overloading, concepts and probably to some extent generic words. Details to be worked out later.

3. **Named parameters** Some formalization of word signatures is needed for duck typing. Only types are needed but optionally You should be
able to name parameters and then access them as special boxes (WHORTH's 'variables'). Maybe also make it possible to define local boxes.
Stack values get a bit anonymous at times. This can be used for environment stuff to.

4. **Simplicity:** Keep it simple. Most what modern FORTH call naive assumptions should hold true for compiling. Duck typing will complicate things a bit but it should be in predictable ways. Optimization should be a separate step and may throw everything off.

5. **Risky mode:** WHORTH will have a risky mode. Words like @ and ! that access/manipulate memory will by risky (overloaded version that use (index buffer) instead of (addr) must not be risky if buffer is bound checked). Any word defined in risky mode will be risky unless explicitly flagged SAFE. Memory corruption bugs are a pain and limiting the amount of code needed to debug those issues is a good thing.

6. **Blue sky:** Some loos plans adding array programming and declarative (logic) programming features (built on the features duck typing demand anyway).

7. **Portability:** As much as possible of WHORTH should have a WHORTH implementation to make porting easy (there may also be target specific native alternative for speed). WHORTH should have target compiling features (considering everything else then the running environment a target - whether the same platform or not). All to make porting easy. The platforms I will focus on are probably Python, WASM and js (as it's needed to use WASM on the web).

8. **Interactivity:** WHORTH should be designed to primarily be used interactively. Rich documentation should be at the prompt including tutorials. Introspection, searching and choosing imports, editing and updating code... all should be comfortably done from the prompt. When target compiling it should be possible to opt out thou because sometimes small cod size matter.

9. **WhorthPedia:** Try to create something better then how libs work today. Based on word for word or paragraph for paragraph (WHORTH's take on clasical FORTH blocks - a few related word). This will probably include some distributed possible P2P networking features. Pretty blue sky this one to.

10. **Concrete:** WHORTH should not hide the concrete platform, it should be accessible. Vertical transparency is important. Possibly platform specific stuff will be flagged risky but **not** hidden.

Some of this things are addressed by standard FORTH, but starting over from scratch and building on trains, duck typing etc I think it can be done better. It is at least worth an attempt.
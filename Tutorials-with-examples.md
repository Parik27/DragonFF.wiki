This page will provide some examples of how to work with a particular DragonFF tool.
<h2>Creating the "pulsation" effect on the marker.</h2>
Note! All images can be viewed in their original resolution using RMB > Open in new tab
<hr></hr>
<p>In this tutorial we will look at how to create a "pulsation" effect on a marker.</p>
<img src="https://psv4.userapi.com/s/v1/d2/_jx7eRRJ5g-FYnkJN1F9u169RAY4oze6Yj583xIt4eKZxqTC522t4RA03SynTStK0aRbZfa1-GbVEQ9uRoKj3zTUs1opa_Ilp3amFp6cOaBejr15_IsoXHqLRGth1nDOUpgoujHFCGXI/pulse_tutorial_example_1_github.gif?dl=1" alt "Example 1" height="372px" width="448px">
<img src="https://psv4.userapi.com/s/v1/d2/btACQFzrs2z9_rWjNriSPSepUPxP45ZMe5HQjOza9QeosRXHakHyp5wx5lAP_lN1lOMjj6rUGho1DsMOAH4mVBqut6iPofY4J-xGRvvB2Hqa7AKoRZu06KXimN-iVpVUwmvU_mBKTLJu/pusle_marker_tutuorial_example_2.gif?dl=1" alt "Example 2" height="372px" width="448px">
<hr></hr>
<details>
<summary>Background</summary>
<ul>
It all started with that I came across <a href="http://aap.papnet.eu/gta/ps2_markers.zip">example</a> of a marker from the PS2 version created by aap (well known in the GTA modding scene).<br>
And his marker had a previously unseen "glow" effect with periods on the mission entry marker.<br>
Later I found out that it was created with the help of his model converter tool <a href="https://gtaforums.com/topic/752450-rel-renderware-file-converter/">convdff</a> but it did not help me achieve the same result on my model.<br>
Also, while examining the game code, an interesting line was found, called C3dMarker, and the values ​​​​m_nPulsePeriod and m_fPulseFraction contained in it.
<p><img src="https://psv4.userapi.com/s/v1/d2/yo3cGip3N4cjIj-r50YILYr_DySi1PsuoFD1L_G6hHjFlrdDZpmScf8FzNxlNRWnaCwl3nj7GUqDJIchQj52PIhk8pJyZrJ8wnjEK8zUdhCGX4rnVa5GUNDL5QOW8_UCno9Sso29LRwD/pulse_marker_tutorial_introduction_code.png?dl=1" alt="Code in game"></p>
Then I began to understand how it works and for a long time I could not understand how to reproduce it on my custom model, but by trial and error - I managed to find a solution.<br>
And only thanks to joint efforts on the server <a href="https://discord.gg/VMq4eT7r">GTA Gropies</a> in Discord we managed to understand and recreate this effect on a custom model.<p>
And the thing turned out to be that in the <a href="http://aap.papnet.eu/gta/ps2_markers.zip">example</a> from aap in the cylinder.dff file, the debugger of his program (as of 2016, as I understand it) mistakenly wrote garbage data in the form of 0xCD to the value where the normal values ​​should be, and this led to this effect.
</ul></details></details>
<details>
<summary>Creating the effect using Blender</summary>
<ul>
I will give an example on a standard cylinder in blender.
<p><img src="https://psv4.userapi.com/s/v1/d2/0OQmT3aOnIS_sXsfUv0pST7d6EsV6s5pI4F9-2LZqiQ3gcP7-baeHnIe1CEmRM4HK-N6X9Bkn34EkdNnJepzh7rTquB-COW9SKnkvzbUTNxmQryuq81W7ruEs1Ojiu6oiPKMkOp-j8mr/pulse_marker_tutorial_create_cylinder_in_blender.png?dl=1" alt="Creating a cylinder in blender" height="388px" width="512px"></p>
<ul>
<details>
<summary>First example on the main page page</summary>
<br>
<ul>
<ol type="1">
<li>Before starting, you must enable the display of split normals.
<p><img src="https://psv4.userapi.com/s/v1/d2/ZvlMxVcHSQQNoozmwvlwElWTMo4kPQ-NBxYUWieH6t4167i36BAUX--dRK5matgYPnp5o2Sx_Ixt4CaHG-WuFxFOmv58FmGlruksndXgnUkbm-Mq7SXCO1WVVjlZUpLsXfxVvtiNVsAm/pulse_tutorial_enable_display_split_normals.png?dl=1" alt="Enabling display of split normals"></p></li>
<li>Select all vertices and merge them using the keyboard shortcut Alt + N and "Merge"
<p><img src="https://psv4.userapi.com/s/v1/d2/h5Ic6FtqrGZOaMqnKYys7-_GmV9YJFeMPkqLSfHV8oKWLvnvJBcb5eHxoTv5hrxFU_IYfTVLtRqLCjq2GoF0qqgkzBeOIaVXCUs4bl1LHU-1HdqbCnSFDKmIZZTKYsVR365u07vkJkAe/pulse_tutorial_merge_vertex.png?dl=1" alt="Merging Normals" height="388px" width="512px"></p></li>
<li>Select all vertices in "Edit Mode" , and in the "Mesh" tab > "Normals" (or the keyboard shortcut Alt + N) select "Point to Target" and assign a value of 1000 to the X axis
<p><img src="https://psv4.userapi.com/s/v1/d2/D4orpuTh7ZZTUfvK9Vd0j6AOv-FnJGphsnlGPOzVs4MtABP-GaWrZ3FZv68BmsWOi0UodTlAXvqe-1KtYTjIATJ-NyvYQdJ9kolq40lFyxibG33ms2uay6gQquEBmTAg4RqhvWYXT9S2/pulse_tutorial_point_to_target.gif?dl=1" alt=""Point to taget" value 1000 on the X axis" height="388px" width="512px"></p></li>
<li>In the "Object" tab > "DragonFF - Export Object" The "Normals" and "Export Custom Split Normals" items must be enabled, after which you can export the model to the game.
<p><img src="https://psv4.userapi.com/s/v1/d2/WbAwYSe8myej0FUTQ69qOL4oy5ekeCbUcz8NIXbN8lfTHVrqGFG0_Ea-bFPY1GH-m2XibJQvDg_TfMwcQq9pc9la2qbpcZw0gdj6rqHNCIX8aQmHX4CDI2e-ZBU-czOv8KsJRHHWrikC/pulse_tutorial_export_custom_split_normals.png?dl=1" alt="Enabling the Export Custom Split Normals item in the Object tab"></p></li>
</ol>
I also attach my <a href="https://psv4.userapi.com/s/v1/d2/Nde9SLMf6Z6igM13foCucl305fpiX_OiY1kK0rpABByhA_DQAoMgz0etQn4IZawl1DzjR-KgOcyOALaRvkH7LqYjHNy8sCMsghmQ6SrhJrbuf3-xnHdwdabYiGu3LiJ9h1ez7REYvrmj/pulse_tutorial_cylinder_example_1.zip?dl=1">DFF</a> file provided in the first example, for personal review.
<p></p>
</ul></details>
<details>
<summary> Second example on the main page</summary>
<ul>
<br>
The algorithm of actions is almost the same as in the first example from 1 to 4.<br>
With the exception of point 3, where you need to select the vertices and set the normals in "Point to taget".<br>
Normals need to be set in a special way, as shown in the animation.
<p><img src="https://psv4.userapi.com/s/v1/d2/3FQkRomsqAND4x369CbptmBfNvWeXDUIiMNFoAm1BvxDylz28HhfIb8dtsf0VcjIuce_6tJJhAic6Wy0-q6-smdIghpm4gacEWJfeIsLv6An6_sbwEIE5wE4IVv2nZlWZtFppVmoXUQy/pulse_tutorial_set_normals_and_point_to_target.gif?dl=1" alt="Setting up normals diagonally" height="388px" width="512px"></p>
For a value of 1000, select the top and bottom vertex diagonally, and for the adjacent vertex, select the top and bottom vertex diagonally as well. for the value -1000.<br><br>
And at the end, do the same as in point 4 of the first example. To consolidate the result, you can turn off and on the values ​​"Export Normals" and "Export Custom Split Normals".
<p><img src="https://psv4.userapi.com/s/v1/d2/a3nbZPFfsM6m8IXcq73LENykRPe9KOTzDSoPXawPcuammAxpk8e7bB1CrPdE3DD35RLk1nnL4QzIht5uI7_osESwEGXDRorervT3vBasFKxhq8ViSz3slrk_fL28c0OdSJPt4LdTy_OV/pulse_tutorial_unset_set_normals.gif?dl=1" alt="Turning Normals Off and On" height="388px" width="512px"></p>
file <a href="https://psv4.userapi.com/s/v1/d2/PPjp1O70wgSKH8I-PELyyA0TlH71QPpl74Q50_ZuAjk1t6wGEIffVWI9im72ZICXTrzfZk2itf51Tp6ac_kqsfgK2Bm_eQ_Yf0_k8VZchAi8_wAW_3BYTLFygObkuw69YS--x0MGSSPv/pulse_tutorial_cylinder_example_2.zip?dl=1">DFF</a> given in the second example, for personal review.
</ul></details></details>
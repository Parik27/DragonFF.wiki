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
<h2>Opening doors on a vehicle in a scissors/butterfly style</h2>
<h4>Note! All images can be viewed in their original resolution using RMB > Open in new tab</h4>
<hr></hr>
<p>In this example, we will create a "Scissor" and "Butterfly" style door opening on a vehicle.</p>
<img src="https://psv4.userapi.com/s/v1/d2/7Z25qKqmaP8Afkr1mZpocYJ2e7pMIwU42EQsQJT8OclMM_JJTXCAiDfRcYV_2eWX5QWNUTsE1cJJ53I0M8dG_D5BXf7rG21nhntx3BmyMQI0OOe5f2C_ck-8CNSLMAwKKLn-IxLN3xNU/scissor_example.gif?dl=1" alt "Scissor" height="372px" width="448px">
<img src="https://psv4.userapi.com/s/v1/d2/LmNNxkcDNbGk11auHF_eZMTmWkwwoy4CmUmTbTlE6jIcbTm35UJP2biDGwOY1MsX4w3rWMmx6g6nCRDfjtS1tif0E1SgYcNvEj_XBtODLH7wp90GtJFgX-72iRHg4gV5V_NVn3QxLf4F/butterfly_example.gif?dl=1" alt "Butterfly" height="372px" width="448px">
<hr></hr>
<details>
<summary>Base</summary>
<ul>
It's not that easy to set up. Keep in mind that the game initially opens the door only in one axis, which is Z.<br>
<br>
In this case, the axes in the model work as follows:<br>
Axis X - Rotating the door to the right is 45°, and rotating it to the left is -45°<br>
Axis Y - Lifting the door is 90°, and lowering it is -90°<br>
Axis Z - Opening the door to the right is 45°, and opening it to the left is -45°<br>
<br>
First, you need to set the door opening point correctly. Each model has its own individual point, but for most models, it is sufficient to set it to the vertex point of the door.
<p><img src="https://psv4.userapi.com/s/v1/d2/_ottGMdrRCUwrBAeXZR9Rs95b3uG1-dwYrmXn4FnicLIVLwBeElaDaFNMeZ3yfdr_0yK1da9pvcMsJV9WYMQIhmv1-LhVFJ2QKCY2VR_kuZte2fC12Ncd5voVelSSQ8mX8t1rEi_pdUm/base_origin.gif?dl=1" alt="Base Origin" height="388px" width="512px"></p>
</ul></details></details>
<details>
<summary>An example for "Scissors"</summary>
<ul>
<ol type="1">
<p><li>We select door geometry objects with the ok and dam tags and empty with the name of the door side (in my case door_lf_dummy)</li></p>
<p><img src="https://psv4.userapi.com/s/v1/d2/3fWDkELOFLGXMRa4boSiCX2xj_OE17M5XigxwZXtvES7obxsRP0XpqrL4HsGv-zHYM92EjNtpGJcbFgF_6XqiAwgqirWohLaUnDoNyg-CUIc0C_ZxR7KFO0Gyi-YcJaWmqADteu8O-DX/select_geometry_objects_and_empty.gif?dl=1" alt="Select geometry objects and empty" height="388px" width="512px"></p>
<p><li>Next, go to the "Transform" tab and set "Mode" to "XZY Euler"</li></p>
<p><img src="https://psv4.userapi.com/s/v1/d2/UlNdi9jWufhzTw0F4PeXe0UDKp6D24RJhfH1qh9MX03bpz3jgQZRCaVfPRmWrmEMH5ctZ_r2A9LCa2Bo8ncAK90za5oaF-7nUxbJ2zq4Vay4AEltzr2yTv5YVlEX3-W_YK4eIkJG7dmf/select_transform_mode_xzy_euler.gif?dl=1" alt="Select transform mode XZY Euler" height="388px" width="512px"></p>
<p><li>First, we will rotate the "Origin" of the geometry.</p></li>
<p>Select the geometry of the doors of the ok and dam parts</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/ZnyRC1Qxn2pQTCOIhD1Mw3dhaOz3G5Kz-HTXmDCQULkTcwP3zY3exWusTEAiJwmAKyxfa_tj2FlZQejBLTZJp-VnTi0UkCotvf1C3fxiwvCFDfUEncfREBVOHUS1utVQRErvj5EjEPGi/select_geometry_objects.gif?dl=1" alt="Select geometry objects" height="388px" width="512px"></p>
<p>Open the "Option" tab and select "Origins" (or use the keyboard shortcut Ctrl + .)</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/8LBfaMxAM_sAqZru24GpeFXDfZH_v75ufDdvgIY5f74iQ_CHzJMhqMpeYNdxOzLyfilvZpbHfyCBwn_XOf_5xfkYeFtVueuPTlzq-8K4-MJbQbArg_Ur6si2iBG4ZW1Svrh6heZ8Xpwh/select_option_origins.gif?dl=1" alt="Select option origins" height="388px" width="512px"></p>
<p>In rotation mode, specify the Y axis rotation in local mode with a value of 90°</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/Zdulgki-7OzMh2kDWvIlX0cA8ctwPhXqZM2CuRW92pvKSzu3LwpKehEerFd5A2UJ7ZnULWu_JZjiUHc0IGnoQnclnHGd641o27RR_y2XhqnFDo5VfId8g7NcmfIBR-CLuu5jxF3h_nmq/rotation_geometric_objects_along_the_n_axis_by_90.gif?dl=1" alt="Rotation of geometric objects along the Y axis by 90°" height="388px" width="512px"></p>
<p><li>And now we will rotate the empty.</p></li>
<p>In the "Option" tab, remove the selection from "Origin" and select "Parents"</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/PmBohsd-c9I0XTupiuzIURAYWZfcz3mArneszngt01GHYW_wxUQkpOdIW_pdMp0z34ukccfTU9yFj2LAOU3L9G8eCb70-PVPfsyIwgl1-4lKHbjAvL0U4wrAQJ9ZlQMZkBgJF-X4L71z/select_option_and_set_parents.gif?dl=1" alt="Select Option and set Parents" height="388px" width="512px"></p>
<p>Selecting the empty door object</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/269aBPcDDjuFCPZ0Hx6psncdvLvvWLiBux-RcOFRQT6Fk9e5OqcktUcA-II92sl28OQPlKsrqACGGRqkGQ6euLyOinUDb142rzVOgzI8NkKAUuf_x21TM4YEP_xMATK0zTyfGAf7nzfN/select_empty_door_object.gif?dl=1" alt="Select empty door object" height="388px" width="512px"></p>
<p>And just like with the origin geometry object, we rotate the dummy along the Y axis by a similar 90°</p>
<p><img src="https://psv4.userapi.com/s/v1/d2/iOGIOkrNO81HlWyWoL4Vz46mAe5WvnxYAM1Hs20WyYZ2c2a7-cNcf1ov14sfEZlvEcQ1dpH6i9fRVmQc_pXWBbC37YwjRXEEFC1ltt75clB2L86V9OAYDZStqfR4zWsK_LgZkqN2pFSn/rotate_empty_door_object.gif?dl=1" alt="Rotate empty door object" height="388px" width="512px"></p>
<p><li>Then copy the empty with the door name (door_lf_dummy) and uncheck the "Export Frame Name" box in the "Export Object".</p></li>
<p><img src ="https://psv4.userapi.com/s/v1/d2/m56OixS-XBct5Toq62hQ2vV9OnjWrcDIhXQRgO-GQUiaJcA8nQ0FIT4QM9kjskiY8Y6S1vKFB1_VqVZ-J6Nor4e82-Rv0H1CifyCqfnwkBa5Vf-lVBvoRPkLl1Pq2rCwqcPDSgt9HuJm/copy_empty_object_and_unselect_export_frame_name.gif?dl=1" alt="Copy empty object and unselect export_frame_name" height="388px" width="512px"></p>
<p><li>We insert the entire hierarchy (door_lf_dummy) into our copy.</p></li>
<p><img src ="https://psv4.userapi.com/s/v1/d2/lFbcNec9METG5dDpwO8fZ5XMcf4asJa7orSFfaA54N4s8iSRo_MCFdB8sFtV60wiGF4eXJoZpmxu__fEDYmegY6T1GRK77ZMkfIer4kj13g3GAAjvab2IDAFD7ks7-Rmqa0BHZrVjEQW/insert_hierarchy_in_empty_copy_object.gif?dl=1" alt="Insert hierarchy in empty copy object" height="388px" width="512px"></p>
</ol>
<br>This completes the action.
<br>For the right side of the doors, the Y axis is set identically.
<br>After all the manipulations done, you can export and check in the game.
</ul></details></details>
<details>
<summary>An example for "Butterfly"</summary>
<ul>
<p>The algorithm of actions is almost the same as in the "Scissors" example, but at the rotation stage, the rotation values for the Z and X axes are added.</p>
<ol type="1">
<p><li>Rotating the "Origin" of the geometry objects
<p>In the rotation mode, we specify the rotation values for the Z -45° axis and for the X -45° axis.
<p><img src ="https://psv4.userapi.com/s/v1/d2/8NwG2XW7zEdha-A5POCD31kD78lA3ZASmbXKqQgyzDLxSdVyLAYgBU5S9Uj5Ujq6Ed3rHoiFekwPNOWV-igwPScvl_uKfIaU2SjxZZnTpEC41yZRXqPbPlzMBiQTZjGRs7eLA4lbvdlO/butterfly_example_rotation_geometry_object_z_and_x.gif?dl=1" alt="Butterfly example rotation geometry object z and x" height="388px" width="512px"></p>
<p><li>Rotating the empty object</p></li>
<p>And just like with the origin of geometry objects, we rotate the empty along the axes by the same ones for the Z -45° axis and for the X -45° axis.</p>
<p><img src ="https://psv4.userapi.com/s/v1/d2/npJhJmqErYCPKk8cZrZzwOhJfQN_uj4VAq_J3xsb4JK7Nbo754tq0e3Yt_f8vVzk1rLq5XJ9G2rPiRJDPS9bYmgANyYq_5L9ge_NpRtUwlyuTCUSyGttlLlJ6HtVk3h-pT1fbFZ8-ckw/butterfly_example_rotation_empty_object_z_and_x.gif?dl=1" alt="Butterfly example rotation empty object z and x" height="388px" width="512px"></p>
</ol>
<br>This completes the actions on the left side, and the same actions are performed on the right side of the doors, but the values of the X and Z axes are mirrored on the right side. 
<br>That is :
<br>If the Z axis on the left side is -45°, it will be 45° for the right side.
<br>If the X-axis on the left side is 45°, it will be -45° for the right side.
</ul></details></details>
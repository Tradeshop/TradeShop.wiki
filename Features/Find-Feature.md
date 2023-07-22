# Find Feature

This feature is designed to allow players to find shops that sell and/or purchase specific items within a specified range.

## Goals
<details>
<summary>Expand</summary>
<table>
    <tbody>
        <tr>
            <td>Goal</td>
            <td>Status</td>
            <td>Ver</td>
            <td>Added in</td>
        </tr>
        <tr>
            <td>Basic Implementation</td>
            <td>Completed</td>
            <td>V1</td>
            <td>2.6.1</td>
        </tr>
        <tr>
            <td>Basic variable command allowing user to choose options</td>
            <td>Completed</td>
            <td>V1</td>
            <td>2.6.1</td>
        </tr>
        <tr>
            <td>Improved text command usability</td>
            <td>Planned</td>
            <td>V2</td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>GUI interface using creative GUI to select items</td>
            <td>Planned</td>
            <td>V2</td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>Track first command with a held compass</td>
            <td>Planned</td>
            <td>V3</td>
            <td>N/A</td>
        </tr>
    </tbody>
</table>

</details>

## Usage
<details>
<summary>Expand</summary>
<table>
    <thead>
        <tr>
            <th colspan="2">Feature Stats</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Usable By</td>
            <td>Players Only</td>
        </tr>
        <tr>
            <td>Requires Permissions</td>
            <td>Yes</td>
        </tr>
        <tr>
            <td>Permissions needed</td>
            <td>tradeshop.info.find</td>
        </tr>
        <tr>
            <td>Command usage</td>
            <td>/tradeshop {command} {options} </td>
        </tr>
        <tr>
            <td><a href="#Listable">Command/Aliases<sup>5</sup></a></td>
            <td>
                <ul>
                  <li>Find</li>
                  <li>Where</li>
                  <li>Near</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Command options</td>
            <td>
                <table>
                    <tbody>
                        <tr>
                            <td><a href="#Listable">Name<sup>5</sup></a></td>
                            <td><a href="#Listable">Aliases<sup>5</sup></a></td>
                            <td>Listable</td>
                            <td>Re-Usable</td>
                            <td>Value Type</td>
                            <td>Examples</td>
                        </tr>
                        <tr>
                            <td>Cost</td>
                            <td>
                                <ul>
                                    <li>C</li>
                                </ul>
                            </td>
                            <td><a href="#Listable">Yes<sup>1</sup></a></td>
                            <td><a href="#ReUsable">Yes<sup>2</sup></a></td>
                            <td>Name of desired cost(s)</td>
                            <td>
                                <ul>
                                    <li>cost:dirt</li>
                                    <li>cost=diamond</li>
                                    <li>c:diamond,gold_ingot</li>
                                    <li>cost=iron_ingot,coal_ore</li>
                                </ul>
                            </td>
                        </tr>
                        <tr>
                            <td>Product</td>
                            <td>
                                <ul>
                                    <li>P</li>
                                </ul>
                            </td>
                            <td><a href="#Listable">Yes<sup>1</sup></a></td>
                            <td><a href="#ReUsable">Yes<sup>2</sup></a></td>
                            <td>Name of desired product(s)</td>
                            <td>
                                <ul>
                                    <li>product:dirt</li>
                                    <li>product=diamond</li>
                                    <li>p:diamond,gold_ingot</li>
                                    <li>product=iron_ingot,coal_ore</li>
                                </ul>
                            </td>
                        </tr>
                        <tr>
                            <td>In-Stock</td>
                            <td>
                                <ul>
                                    <li>S</li>
                                    <li>InStock</li>
                                    <li>Stock</li>
                                </ul>
                            </td>
                            <td>No</td>
                            <td>No</td>
                            <td><a href="#Boolean">Boolean<sup>3</sup></a></td>
                            <td>
                                <ul>
                                    <li>stock:true</li>
                                    <li>stock=false <a href="#Default">(Default<sup>4</sup>)</a></li>
                                </ul>
                            </td>
                        </tr>
                        <tr>
                            <td>Range</td>
                            <td>
                                <ul>
                                    <li>R</li>
                                    <li>D</li>
                                    <li>Distance</li>
                                </ul>
                            </td>
                            <td>No</td>
                            <td>No</td>
                            <td><a href="#Integer">Integer<sup>6</sup></a></td>
                            <td>
                                <ul>
                                    <li>distance:31</li>
                                    <li>range=64 <a href="#default-find-range">(Default)</a></li>
                                </ul>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </td>
        </tr>
        <tr>
            <td>Config Options</td>
            <td>
                <table>
                    <tbody>
                        <tr>
                            <td>Name</td>
                            <td>Path</td>
                            <td>Value Type</td>
                            <td>Default Value</td>
                            <td>Note</td>
                        </tr>
                        <tr>
                            <td>max-find-range</td>
                            <td>global-options: global-find-options</td>
                            <td><a href="#Integer">Integer<sup>6</sup></a></td>
                            <td>256</td>
                            <td>
                                <ul>
                                    <li>This sets the maximum value any player can use in a find command.</li>
                                    <li>Setting this value to 0 will disable the find command.</li>
                                    <li>Larger values can lead to exponential increase in server lag during find commands.</li>
                                    <li>Minimal testing done above 256.</li>
                                </ul>
                            </td>
                        </tr>
                        <tr>
                            <td><p id="default-find-range">default-find-range</p></td>
                            <td>global-options: global-find-options</td>
                            <td><a href="#Integer">Integer<sup>6</sup></a></td>
                            <td>64</td>
                            <td>
                                <ul>
                                    <li>This sets the default range of a find command if none is specified</li>
                                    <li>Larger values can lead to exponential increase in server lag during find commands.</li>
                                </ul>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </td>
        </tr>
    </tbody>
</table>


</details>

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

<p id="Listable">
1. Listable options can reference multiple values together. 
They are separated with a comma(,) and must not have any spaces. <br/>
For Example: "cost:dirt,stone" would look for shops with a cost of dirt <b>AND</b> stone
</p>
<p id="ReUsable">
2. Re-Usable can be used multiple times in a single command. 
They each will have their own option name and separator(: or =) and will be treated as separate options. <br/>
For Example: "cost:dirt cost:stone" would look for shops with a cost of dirt <b>OR</b> stone
</p>
<p id="Boolean">
3. A boolean value is either True or False <br/>
Other True options: t, tru, yes, y, all
</p>
<p id="Default">
4. Values marked by this would be used if the option is not specified
</p>
<p id="Case">
5. Commands and Option names/aliases are not case-sensitive. (A=a)
</p>
<p id="Integer">
6. An integer value is a whole number with no seperating characters (, or .)<br/>
Examples: 1, 5, 1000, 354, 10738
</p>


<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

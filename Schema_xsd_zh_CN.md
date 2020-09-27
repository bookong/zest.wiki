# 单元测试用例文件格式说明

* [XSD 文档](https://github.com/bookong/zest/blob/master/src/main/resources/com/github/bookong/zest/zest-data-1.0.xsd)

## Zest 、Sources 和 Param 元素

* Zest 元素是根元素。
* 定义如下：

```xml
<xsd:element name="Zest">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element name="Description" type="xsd:string"/>
            <xsd:element ref="data:Sources"/>
            <xsd:element ref="data:Param"/>
        </xsd:sequence>
        <xsd:attribute name="Version" type="xsd:float" default="1.0"/>
        <xsd:attribute name="CurrentTime" type="xsd:string"/>
    </xsd:complexType>
</xsd:element>

<xsd:element name="Sources">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Source" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>

<xsd:element name="Param">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:ParamField" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```

### Zest 元素属性

![Zest 元素属性](http://bookong.github.io/zest/images/xsd/zest_attr.png)

#### Version

* 版本
* 可选，默认为 1.0

#### <a id="a_attr_current_time">CurrentTime</a>

* 数据源当前时间。
* 可选，默认为空
* 格式为 "yyyy-MM-dd'T'HH:mm:ss.SSSX" 其中 "X" is ISO 8601 时区表示。
    * 例如北京时间 "2020-08-09 10:12:00" 表示为 "2020-08-09T10:12:00.000+08:00"
* 这个属性的目的是为了测试与当前时间有关的查询情况，这个时间会被当成你当前的时间。
* 当设定了这个值后，用来初始化数据库的数据如果是日期类型，自动进行偏移运算再写入。进行验证时也会自动计算偏移值再验证。

### Zest 元素子元素

![Zest 子元素](http://bookong.github.io/zest/images/xsd/zset_element.png)

#### Description

* 单元测试的描述信息。
* 运行时会打印在日志中

#### Sources

* 数据源列表
* Sources 元素下面是一个 <a href="#a_source">Source 元素</a> 的列表。
* 子元素列表可以为空。

#### Param

* 测试参数
* Param 元素下面是一个 <a href="#a_param_field">ParamField 元素</a> 的列表。
* 子元素列表可以为空。

---

## <a id="a_source">Source 元素</a>

* 数据源：一个数据源表示对应的一个关系型数据库或者 MongoDB 库。
* 数据源必须对应 @ZestSource 注释绑定的操作器对象 （目前支持 javax.sql.DataSource 或 org.springframework.data.mongodb.core.MongoOperations ）这样才能通过操作器自动的初始化数据和验证。
* 定义如下：

```xml
<xsd:element name="Source">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Init"/>
            <xsd:element ref="data:Verify"/>
        </xsd:sequence>
        <xsd:attribute name="Id" type="xsd:NMTOKEN" use="required" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![Source 元素属性](http://bookong.github.io/zest/images/xsd/source_attr.png)

#### Id

* 数据源 ID。
* 必须对应 @ZestSource(value = "someId") 绑定的值。

### 子元素

![Source 子元素](http://bookong.github.io/zest/images/xsd/source_element.png)

#### Init

* 初始化数据
* 参考 <a href="#a_init">Init 元素</a>

#### Verify

* 验证数据
* 参考 <a href="#a_verify">Verify 元素</a>

---

## <a id="a_param_field">ParamField 元素</a>

* 测试参数字段。通过这个元素的内容自动组装测试参数对象，测试参数对象必须是 `com.github.bookong.zest.testcase.ZestParam` 的子类
* 定义如下：

```xml
<xsd:element name="ParamField">
    <xsd:complexType>
        <xsd:simpleContent>
            <xsd:extension base="xsd:string">
                <xsd:attribute name="Name" type="xsd:string" use="required" />
            </xsd:extension>
        </xsd:simpleContent>
    </xsd:complexType>
</xsd:element>
```

### 属性

![ParamField 元素](http://bookong.github.io/zest/images/xsd/paramField.png)

#### Name

* 测试参数对象的属性名称。

### 元素内容

* 元素内容用于自动给测试参数对象赋值。
    * 如果参数对象属性类型是基本类型、Integer、Long、Boolean、Double、Float 或 String。则元素内容经过直接转换后赋值。
    * 如果参数对象属性是时间类型（Date），且前面的 <a href="#a_attr_current_time">CurrentTime 属性</a> 不为空，则日期会自动转换后赋值。
    * 其他类型参数尝试将元素内容作为 JSON 内容解析后赋值。

---

## <a id="a_init">Init 元素</a>

* 初始化数据
* 在测试代码演练阶段（exercise）之前使用这些数据对目标数据库初始化。
* 定义如下：

```xml
<xsd:element name="Init">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Table" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```

### 子元素

![Init 子元素](http://bookong.github.io/zest/images/xsd/init_element_2.png)

#### Table

* 数据表列表
* 参考 <a href="#a_table">Table 元素</a>

---

## <a id="a_verify">Verify 元素</a>

* 验证数据
* 在测试代码验证阶段（verify）之后使用这些数据对目标数据库自动验证。
* 定义如下：

```xml
<xsd:element name="Verify">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Table" minOccurs="0" maxOccurs="unbounded"/>
        </xsd:sequence>
        <xsd:attribute name="Ignore" type="xsd:boolean" default="false" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![Verify 元素属性](http://bookong.github.io/zest/images/xsd/verify_attr.png)

#### Ignore

* 是否或略验证
* 可选，默认值 false

### 子元素

![Verify 子元素](http://bookong.github.io/zest/images/xsd/verfiy_element.png)

#### Table

* 数据表列表
* 参考 <a href="#a_table">Table 元素</a>

---

## <a id="a_table">Table 元素</a>

* 抽象的数据表，可能对应的是关系型数据库里的表，也可能对应 MongoDB 的 Collection。
* 定义如下：

```xml
<xsd:element name="Table">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Sorts" minOccurs="0" />
            <xsd:element ref="data:Rules" minOccurs="0" />
            <xsd:element ref="data:Data" minOccurs="0" maxOccurs="unbounded" />
        </xsd:sequence>
        <xsd:attribute name="Name" type="xsd:string" use="required"/>
        <xsd:attribute name="EntityClass" type="xsd:string" />
        <xsd:attribute name="Ignore" type="xsd:boolean" default="false" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![Table 元素属性](http://bookong.github.io/zest/images/xsd/table_attr.png)

#### Name

* 对应的表名
* 必填。
    * 对于关系型数据库是表名
    * 对于 MongoDB 不对应 Collection 名称，因为 MongoDB 是靠 <a href="#a_entity_class">EntityClass 属性</a> 来关联 Collection。所以对于 MongoDB 来说，只用于关联初始化数据与验证数据使用。
    
#### <a id="a_entity_class">EntityClass</a>

* 数据实体类名
* 在 <a href="#a_init">Init 元素</a> 下的 <a href="#a_table">Table 元素</a> 中，如果对应 MongoDB 数据时必填。是 MongoDB 数据实体类名。

#### Ignore

* 是否忽略验证
* 可选，默认 false。
* 在 <a href="#a_verify">Verify 元素</a> 下的 <a href="#a_table">Table 元素</a> 中才有意义。

### 子元素

![Table 子元素](http://bookong.github.io/zest/images/xsd/table_element.png)

#### Sorts

* 可选的排序规则列表
* 在 <a href="#a_verify">Verify 元素</a> 下的 <a href="#a_table">Table 元素</a> 中才有意义。
* 子元素参考 <a href="#a_sort">Sort 元素</a>
* 子元素至少有一个
* 定义如下：

```xml
<xsd:element name="Sorts">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Sort" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```

#### Rules

* 可选的验证规则列表
* 在 <a href="#a_verify">Verify 元素</a> 下的 <a href="#a_table">Table 元素</a> 中才有意义。
* 子元素参考 <a href="#a_rule">Rule 元素</a>
* 子元素至少有一个
* 定义如下：

```xml
<xsd:element name="Rules">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:element ref="data:Rule" maxOccurs="unbounded"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:element>
```

#### Data

* 具体数据列表
* 数据是用 JSON 形式记录的内容，可以用来表示数据库记录或者 MongoDB 的 Collection 数据内容。
* 定义如下：

```xml
<xsd:element name="Data" type="xsd:string" />
```

---

## <a id="a_sort">Sort 元素</a>

* 排序规则
* 定义如下：

```xml
<xsd:element name="Sort">
    <xsd:complexType>
        <xsd:attribute name="Field" type="xsd:string" use="required"/>
        <xsd:attribute name="Direction" default="asc">
            <xsd:simpleType>
                <xsd:restriction base="xsd:NMTOKEN">
                    <xsd:enumeration value="asc"/>
                    <xsd:enumeration value="desc"/>
                </xsd:restriction>
            </xsd:simpleType>
        </xsd:attribute>
    </xsd:complexType>
</xsd:element>
```

### 属性

![Sort 元素属性](http://bookong.github.io/zest/images/xsd/sort_attr.png)

#### Field

* 排序的字段

#### Direction

* 排序的方向
* 取值必须是 `asc` 或 `desc`

---

## <a id="a_rule">Rule 元素</a>

* 自动验证规则
* 当 <a href="#a_data">Data 元素</a> 中没有明确指定数据，且匹配上自动验证规则的时候，使用规则进行验证。
* 定义如下：

```xml
<xsd:element name="Rule">
    <xsd:complexType>
        <xsd:sequence>
            <xsd:choice>
                <xsd:element ref="data:RegExp"/>
                <xsd:element ref="data:CurrentTime"/>
                <xsd:element ref="data:FromCurrentTime"/>
                <xsd:element ref="data:Range"/>
            </xsd:choice>
        </xsd:sequence>
        <xsd:attribute name="Field" type="xsd:string" use="required" />
        <xsd:attribute name="Nullable" type="xsd:boolean" default="false" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![Rule 元素属性](http://bookong.github.io/zest/images/xsd/rule_attr.png)

#### Field

* 字段名
* 必填
* 自动验证规则匹配的字段名。如果是 MongoDB 中带有复杂结构的对象，只能对第一层属性进行自动验证。需要自己扩展 `com.github.bookong.zest.executor.MongoExecutor` 来实现复杂多层级对象的验证。

#### Nullable

* 数据是否可以为空。
* 可选，默认为 false
* 如果 Nullable = "false" 且实际数据为 NULL，将导致断言失败。

### 子元素

![Rule 子元素](http://bookong.github.io/zest/images/xsd/rule_element.png)

#### RegExp

* 四选一的验证规则
* 使用正则表达式验证，如果使用它，元素内容为使用的正则表达式。
* 定义如下：

```xml
<xsd:element name="RegExp" type="xsd:string" />
```

#### CurrentTime

* 四选一的验证规则
* 当前时间规则
* 参考 <a href="#a_rule_current_time">CurrentTime 元素</a>

#### FromCurrentTime

* 四选一的验证规则
* 距离当前一定时间规则
* 参考 <a href="#a_rule_from_current_time">FromCurrentTime 元素</a>

#### Range

* 四选一的验证规则
* 数字在一个指定范围内
* 参考 <a href="#a_rule_range">Range 元素</a>

---

## <a id="a_rule_current_time">CurrentTime 元素</a>

* 该规则断言这个字段是当前时间
* 定义如下：

```xml
<xsd:element name="CurrentTime">
    <xsd:complexType>
        <xsd:attribute name="Offset" type="xsd:int" default="1000" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![CurrentTime 元素属性](http://bookong.github.io/zest/images/xsd/currentTime_attr.png)

#### Offset

* 精度误差，单位毫秒
* 可选，默认 1000 毫秒

---

## <a id="a_rule_from_current_time">FromCurrentTime 元素</a>

* 该规则断言这个字段是距离当前一定时间的值
* 定义如下：

```xml
<xsd:element name="FromCurrentTime">
    <xsd:complexType>
        <xsd:attribute name="Min" type="xsd:int" use="required" />
        <xsd:attribute name="Max" type="xsd:int" use="required" />
        <xsd:attribute name="Unit" use="required">
            <xsd:simpleType>
                <xsd:restriction base="xsd:NMTOKEN">
                    <xsd:enumeration value="day"/>
                    <xsd:enumeration value="hour"/>
                    <xsd:enumeration value="minute"/>
                    <xsd:enumeration value="second"/>
                </xsd:restriction>
            </xsd:simpleType>
        </xsd:attribute>
        <xsd:attribute name="Offset" type="xsd:int" default="1000" />
    </xsd:complexType>
</xsd:element>
```

### 属性

![FromCurrentTime 元素属性](http://bookong.github.io/zest/images/xsd/fromCurrentTime_attr.png)

#### Min

* 距离当前时间的最小值，可以为负数
* 必选

#### Max

* 距离当前时间的最大值，可以为负数
* 必选

#### Unit

* 上面 `Min` 与 `Unit` 两个属性的时间单位
* 必须是下列值之一
    * `day` 天
    * `hour` 小时
    * `minute` 分钟
    * `second` 秒

#### Offset

* 精度误差，单位毫秒
* 可选，默认 1000 毫秒

---

## <a id="a_rule_range">Range 元素</a>

* 该规则断言这个字段是一个数字，且在指定范围内
* 定义如下：

```xml
<xsd:element name="Range">
    <xsd:complexType>
        <xsd:attribute name="From" type="xsd:double"/>
        <xsd:attribute name="IncludeFrom" type="xsd:boolean" default="true"/>
        <xsd:attribute name="To" type="xsd:double"/>
        <xsd:attribute name="IncludeTo" type="xsd:boolean" default="true"/>
    </xsd:complexType>
</xsd:element>
```

### 属性

![FromCurrentTime 元素属性](http://bookong.github.io/zest/images/xsd/range_attr.png)

#### From

* 从这个值开始，与 To 属性至少有一个

#### IncludeFrom

* 判断时是否包含 From 属性值

#### To

* 到这个值结束，与 From 属性至少有一个

#### IncludeTo

* 判断时是否包含 To 属性值

---
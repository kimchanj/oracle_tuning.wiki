-- mapper-mybatis-matlYMS-judgement.xml

<!-- ##################################################### 
	  						Verify
	 ##################################################### -->
	 
   <!-- Verify화면 LIST -->
    <select id="getVerifyUnitShipmentList"  parameterType="parameterMap" resultType="parameterMap">
        /* MatlWP-mbp.matlYMS.judgement.getVerifyUnitShipmentList-20170718-puha.kim */ 
        WITH HIST1 AS (
            SELECT A.*
                 , ROW_NUMBER () OVER (PARTITION BY PARAMETER, BASE_NO ORDER BY SEQ DESC, SHIP_DATE DESC, SHIP_ID DESC) AS RK
              FROM (                  
                    SELECT <if test="@SDPComparator@isNotEmpty(mode) and mode=='BATCH'">                    
                                <choose>
                                    <when test="mType=='WAFER_300'  or mType=='CARRIER_WAFER'">
                                        /*+ leading(E F)*/
                                    </when>
                                    <otherwise>
                                        /*+ index(C idx_mat_value02)*/
                                    </otherwise>
                                </choose>   
                            </if>
                            <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'">                
                                        /*+ index(C idx_mat_value02)*/
                            </if>                           
                            /* 20190709 쿼리문 변경으로 힌트 사용 변경 */
                            <if test="@SDPComparator@isEmpty(mode)">                    
                                <choose>
                                    <when test="mType=='WAFER_300'  or mType=='CARRIER_WAFER'">
                                        /*+ leading(E F) USE_NL(A) INDEX (B IDX_MAT_MATERIAL_UNIT06_NEW)*/
                                    </when>
                                    <otherwise>
                                        /*+ index(C idx_mat_value02)*/
                                    </otherwise>
                                </choose>   
                            </if>                           
                        0  SEQ,
                        A.SHIP_ID,
                        A.SHIP_DATE,
                        B.MATERIAL_UNIT_ID,
                        B.MANU_DATE,
                        E.SPEC_ID,
                        E.M_TYPE,
                        E.VENDOR,
                        E.MATERIAL,
                        E.GRADE,
                        E.TYPE,
                        F.PARAMETER,
                        B.LOT_NO,
                        B.CYLINDER_NO,
                        B.REMARK3,
                        DECODE (E.X_AXIS,'REMARK3', B.REMARK3, 'CYLINDER_NO', B.CYLINDER_NO, B.LOT_NO) AS BASE_NO,
                        TO_NUMBER(C.VALUE)  VALUE,
                        F.SUB_CHART,
                        F.SENSIBILITY,
                        F.USL,
                        F.LSL,
                        F.UCL,
                        F.LCL,
                        F.CL,
                        F.EWMA_UCL,
                        F.EWMA_LCL,
                        F.UWL,
                        F.LWL,
                        A.TOTAL_QTY,
                        A.LOT_COUNT,
                        B.SCOMMENT,
                        A.VENDOR_COMMENT,
                        A.BL_NO,
                        A.PO_NO,
                        A.INVOICE_NO,
                        A.INFILE_DATE,
                        F.SPC_RULE1,
                        F.SPC_RULE2,
                        F.SPC_RULE3,
                        F.SPC_RULE4
                   FROM MAT_VALUE C,
                        MAT_MATERIAL_UNIT B,
                        MAT_SHIPMENT A,
                        MAT_SPEC_INFO E,
                        MAT_SPEC_DETAIL F
                  WHERE E.M_TYPE    = #{mType}
                    AND E.VENDOR    = #{vendor}
                    AND E.MATERIAL  = #{material}
                   	<if test="@SDPComparator@isNotEmpty(grade) and grade!='UNKNOWN'">
                    AND E.GRADE     = NVL(#{grade}, 'UNKNOWN')
                    </if>
               		<if test="@SDPComparator@isNotEmpty(type) and type!='UNKNOWN'">
                    AND E.TYPE      = NVL(#{type}, 'UNKNOWN')
                    </if>
                    AND A.SHIP_ID = B.SHIP_ID
                    AND A.SHIP_DATE = B.SHIP_DATE
                    AND B.SHIP_ID = C.SHIP_ID
                    AND B.SHIP_DATE = C.SHIP_DATE
                    AND B.M_TYPE = C.M_TYPE
                    AND E.M_TYPE = B.M_TYPE
                    AND B.MATERIAL_UNIT_ID = C.MATERIAL_UNIT_ID
                    AND E.SPEC_ID = F.SPEC_ID
                    AND E.M_TYPE = A.M_TYPE
                    AND E.VENDOR = A.VENDOR
                    AND E.MATERIAL = A.MATERIAL
                    AND E.GRADE     = NVL(A.GRADE,'UNKNOWN')
                    AND E.TYPE     =NVL(A.TYPE,'UNKNOWN')
                    AND F.PARAMETER = UPPER (C.ITEM_NAME)                    
                <choose>
                    <when test="mType=='WAFER_300'  or mType=='CARRIER_WAFER'">
                        /* 20190709 spec이 있고 거래선이 없는 경우만 조회 조건 추가, 화면에서 조건이 빠짐 */
                        AND ((F.LSL IS NOT NULL AND F.LCL IS NULL) OR (F.USL IS NOT NULL AND F.UCL IS NULL))
                    </when>
                </choose>
                
                <if test="@SDPComparator@isNotEmpty(mode)">                 
                    <choose>
                        <when test="mType=='WAFER_300'  or mType=='CARRIER_WAFER'">
                            AND A.SHIP_DATE BETWEEN TRUNC(ADD_MONTHS(SYSDATE,-2)) AND TRUNC(SYSDATE)
                        </when>
                        <otherwise>
                            AND A.SHIP_DATE BETWEEN TRUNC(ADD_MONTHS(SYSDATE,-6)) AND TRUNC(SYSDATE)
                        </otherwise>
                    </choose>   
                </if>
                 <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'">                                       
                            AND A.SHIP_DATE BETWEEN TRUNC(ADD_MONTHS(SYSDATE,-6)) AND TRUNC(SYSDATE)                      
                </if>
                <if test="@SDPComparator@isEmpty(mode)">    
                    AND A.SHIP_DATE BETWEEN TO_DATE (#{txtStartDt},'YYYY-MM-DD') AND TO_DATE(#{txtEndDt}, 'YYYY-MM-DD')
                </if> 
                    AND B.RESULT IN ('Approved','Reject','CO','W/I','Qual')
                    AND (C.SUBITEM_NAME = 'AVG' OR C.SUBITEM_NAME IS NULL)
                    AND C.SKIND = 'DA'
                <if test="@SDPComparator@isNotEmpty(arrParaCOA)">
                    AND F.PARA_COA IN
                        <foreach item="item" index="index" collection="arrParaCOA" open="(" separator="," close=")">
                          #{item}
                        </foreach>
                </if>  
                <if test="@SDPComparator@isNotEmpty(systemLocale) and systemLocale != 'SAS' and @SDPComparator@isNotEmpty(mode)">      
                    AND F.PARA_COA = '0'
                </if>
                <if test="@SDPComparator@isNotEmpty(mode) and mode=='GAS_CYLINDER'">      
                    AND F.PARA_COA = '0' 
                </if>
                    AND REGEXP_INSTR(C.VALUE,'^[+-]'||CHR(63)||'\d*(\.'||CHR(63)||'\d*)$') = 1
                    AND C.VALUE NOT IN ('+','-','.')
            ) A
        ), 
// about the SW Algorithm 

## Algorithm Pseudocode
**Matrix Generation and Filling**   

    Given: String s1 with length m , String s2 with length n
    
        // initialize matrix, M
        
        // score cells in matrix
        for i=1 to m
            for j=1 to n
            
                // initialization: max is 0
                max = 0 
                
                // first comparison: west cell (deletion)
                score = M[i][j-1] + gapScore
                if( score > max )
                    max = score
                
                // second comparison: north cell (insertion)
                score = M[i-1][j] + gapScore
                if( score > max )
                    max = score
                
                // last comparison: north-west cell (alignment)
                base1 = s1[j-1]
                base2 = s2[i-1]
                
                if( base1 == base2 )              // match
                    alignmentScore = matchScore
                else                              // mismatch
                    alignmentScore = mismatchScore
                
                score = M[i-1][j-1] + alignmentScore
                if( score > max )
                    max = score
                
                // finished all comparisons
                M[i][j] = max
        
        // return completed matrix
        return M

**Extracting Optimal Alignments from Completed Matrix**

    Given: Matrix M, String s1 with length m , String s2 with length n
    
        // find cells with the maximum score
        startingCells = list of cells with maximum score
        
        // find optimal alignment for each starting cell
        optimalAlignments = list of optimal alignments, initially empty
        
        for( cell : startingCells )
            
            stack = initially empty Stack - keep track of cells in the alignment
            i,j = coordinates of cell
            
            // backtrack from starting cell to find optimal alignment
            while( cell.score > 0 )
                
                // alignment score - max score was from NW cell
                if( cell.score is an alignment score )
                    base1 = s1[j-1]
                    base2 = s2[i-1]
                    stack.push( {base1,base2} )
                    i = i-1
                    j = j-1
                
                // insertion score - max score was from north cell
                else if( cell.score is an insertion score )
                    base1 = GAP
                    base2 = s2[i-1]
                    stack.push( {base1,base2} )
                    i = i-1
                
                // deletion score - max score was from west cell
                else
                    base1 = s1[j-1]
                    base2 = GAP
                    stack.push( {base1,base2} )
                    j = j-1
                
            // completed alignments - pop stack to get optimal alignment
            for( bases : stack )
                a1 = a1 + bases[0]
                a2 = a2 + bases[1]
            
            optimalAlignments.add( {a1,a2} )
        
        // return optimal alignments
        return optimalAlignments
    
